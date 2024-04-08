To support the full query in the earlier example:

```SQL
select
    l_returnflag,
    l_linestatus,
    sum(l_quantity) as sum_qty,
    sum(l_extendedprice) as sum_base_price,
    sum(l_extendedprice*(1-l_discount)) as sum_disc_price,
    sum(l_extendedprice*(1-l_discount)*(1+l_tax)) as sum_charge,
    avg(l_quantity) as avg_qty,
    avg(l_extendedprice) as avg_price,
    avg(l_discount) as avg_disc,
    count(*) as count_order
from
    lineitem
where
    l_shipdate <= date '1998-09-01'
group by
    l_returnflag,
    l_linestatus
order by
    l_returnflag,
    l_linestatus;
```

We need to combine the protocol building blocks mentioned earlier. Next, we first discuss a quick fix on indicator generation when the database size is not an exact multiple of slot number `n`. Then, we break down the query to see how to support each part.

## Indicator generation

After applying equality checks and range queries, and combining them with the boolean circuit, we have the final encrypted indicator vectors that show which records are selected. However, when the database size is not an exact multiple of slot number `n`, we also need to make sure the padded part is zeroized so that they do not affect the final result. As an example, consider a database with 6 records when n=4, if we pad the database with zeros, adding two more records,

```
rid,col
0,10
1,20
2,20
3,10
4,20
5,10
(padded below, does not exist in the actual database)
0,0
0,0
```

For query:

```sql
where
  col < 15
```

We will have two indicators

```
Ind_0: Enc([1,0,0,1])
Ind_1: Enc([0,1,1,1])
```

Note that if we apply COUNT aggregation here by just adding up the indicators, we will get a wrong answer of 5 (the correct answer should be 3).

To avoid mistakenly selecting a padded record, we can apply a masking for the last indicator vector to ensure that no extra padded records are selected.

Following the example, knowing we have only 6%4 = 2 elements in the final record, we construct mask [1 1 0 0], where the first 2 elements are set to one and others are set to zero. Then with multiplication, we can ensure correct selections without padded records.

```
Ind_1: Enc([0,1,1,1])
Mask:      [1,1,0,0]
Ind_1 * Mask 
         = [0,1,0,0] 
```

## Group by

```sql
group by
    l_returnflag,
    l_linestatus
```

Because the GROUP BY part is public, the server can preprocess the records to form new databases for each group. Then the rest of the query is applied to each of these new databases to get separate results. Then the separate results are sent back to the client.

Note that, when the slots in the ciphertext might not be used up by the result from one group, the server can further merge the ciphertext with additions and rotations. We will discuss the merging procedure later when we discuss subqueries. 

## Precompute formulas

```sql
    sum(l_extendedprice*(1-l_discount)) as sum_disc_price,
```

Similarly, the formula is public and known by the server, so the server can preprocess the records to create a new column, performing calculations in plaintext for all records in the table. Note that here, the server also needs to convert the data format to unsigned integers as mentioned in the previous sections.

## Reorganize AVG

```sql
    avg(l_quantity) as avg_qty,
```

The AVG aggregation can be supported by performing SUM and COUNT aggregation from the server side, and then locally computing the average on the client side. 

## Handle multiple subqueries

```sql
    sum(l_quantity) as sum_qty,
    sum(l_extendedprice) as sum_base_price,
    ...
```

There are a few potential optimizations when multiple subqueries exist from the request from the client.
1. The procedure to compute the encrypted indicator vector is the same for different subqueries, thus the server only needs to do it once.
2. To minimize communication, it is ideal for the server to return as few ciphertexts as possible. Thus the result from multiple aggregation subqueries should be merged. With the query template and the database schema, both the client and the server can determine a starting offset in the ciphertext for each aggregation query. Note that COUNT aggregation usually takes one slot, while SUM aggregation usually takes more (e.g. each SUM aggregation on 42-bit decimal takes 14 slots).

```
result = [a b b b b b b b b b b b b b b c d d ...]
      [CNT↑][<-----SUM()--↑---------->][↑CNT] ...      
```

## Order by

```sql
order by
    l_returnflag,
    l_linestatus
```

The ORDER BY can be handled after decryption from the side of the client.

Now we have finished explaining the main PrivShare aggregation protocol and have covered all operators for the example query. ✅ 