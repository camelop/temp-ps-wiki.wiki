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

We need to combine the protocol building blocks mentioned earlier.

# :construction: below to be revised

## End to end flow
- Discuss when the database size is not an exact multiple of slot number `n`

## Group by

```sql
group by
    l_returnflag,
    l_linestatus
```

- As the group by command is public, group the records to form new tables
- The same subqueries are executed on each of these tables

## Precompute formulas

```sql
    sum(l_extendedprice*(1-l_discount)) as sum_disc_price,
```
- Generate the record for `l_extendedprice*(1-l_discount)` in `lineitem` first
- also convert the data format to be unsigned k-bit integers (method is mentioned in the earlier section)

## Reorganize AVG

```sql
    avg(l_quantity) as avg_qty,
```
- Break it into  `sum(l_quantity)`, and `count(l_quantity)`, or `count(*)` which is the same in this query

## Handle multiple subqueries

```sql
    sum(l_quantity) as sum_qty,
    sum(l_extendedprice) as sum_base_price,
    ...
```
- To minimize communication, it is ideal for the server to return as few ciphertexts as possible. Thus the result from multiple aggregation subqueries should be merged. 
- With the query template and the database schema, both the client and the server can determine a starting offset in the ciphertext for each aggregation query. Note that COUNT aggregation usually takes one slot, while SUM aggregation usually takes more (e.g. each SUM aggregation on 42-bit decimal takes 14 slots).
```
result = [a b b b b b b b b b b b b b b c d d ...]
      [CNT↑][<-----SUM()--↑---------->][↑CNT] ...      
```

## Order by

- Handled from the client side.

## Potential enhancement in deployment

- Results from multiple different queries, if submitted together, can be also returned with a merged result.