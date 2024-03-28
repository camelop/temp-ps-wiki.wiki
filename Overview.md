PrivShare is designed for private query processing between two parties: a client with a query (e.g. in SQL), and a server/data provider with a database. The privacy goal is to hide the sensitive query parameters from the server, protecting the privacy of the client. 

For example (from [TPC-H page 29](https://www.tpc.org/tpc_documents_current_versions/pdf/tpc-h_v2.17.1.pdf#page=29)), in the following query:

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

The statistics in the query result are determined by the range of dates being asked. In a private investigation, a client may want to hide the range information from the query parameter (`date '1998-09-01'`) while still being able to get the result.

Without asking the client to download the whole database, a private query processing protocol allows the server to process the query without knowing the actual values of the query parameters.
Note that, hiding the query parameter requires the server to have no access to any information derived from the query parameter, including
- which set of records matches the query predicate, what is being filtered
- any intermediate results during the aggregation procedure, and
- the final query result.

The server needs to finish the complete processing pipeline of the query without any information derived from that query parameter. How to hide the entire pipeline with cryptography becomes the key challenge.

Concretely, in PrivShare, it is done by using homomorphic encryption. 
- The client sends the query parameters in an encrypted form. 
- The server processes the query under homomorphic encryption and sends the results. 
- Then the client receives the response which is the query result encrypted by the key from the client. 

Because the server does not have the key, it cannot learn any information related to the query parameter.

---

- [x] :apple: [TG: It will be good to add a discussion of any strawman solutions that don't work. For example, to a lay reader, it will be helpful to clarify that hiding (`date '1998-09-01'`) is not just hiding what is filtered out. But the aggregations also have to be hidden. Cannot even reveal to the database server the result of the aggregation. So the entire pipeline has to be hidden.]
  - [XY: clarification added]