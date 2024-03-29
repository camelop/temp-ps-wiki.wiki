As mentioned earlier, the protocol targets the privacy-preserving processing of aggregation queries. For the discussion of the protocol, we simplify the aforementioned [TPC-H query](https://www.tpc.org/tpc_documents_current_versions/pdf/tpc-h_v2.17.1.pdf#page=29) into the following form. We will discuss how to support the full query in later sections.

```SQL
select
    sum(l_quantity)
from
    lineitem
where
    l_shipdate <= date '1998-09-01'
```

Concretely, the table `lineitem` in the database can be treated as a list of records (irrelevant columns omitted). For example,

```csv
l_quantity,l_shipdate 
27.0,1994-01-16
2.0,1993-12-04
26.0,1993-10-29
50.0,1994-08-08
37.0,1992-04-27
31.0,1993-10-29
32.0,1993-12-09
5.0,1993-12-09
40.0,1992-07-21
39.0,1992-07-02
43.0,1992-07-10
26.0,1995-04-20
41.0,1994-02-21
48.0,1994-08-17
32.0,1994-08-24
17.0,1994-07-02
...
```

Note that, for the efficiency of the query, we need to carefully consider the data type for each column. Following the definition of TPC-H, `l_quantity` is a 42-bit decimal, and `l_shipdate` is in a certain range that can be expressed within 16-bits. For simplicity when processed under homomorphic encryption, in PrivShare, we can convert the values in the column into unsigned integers with the corresponding bit length. 

---

- [x] :apple: [TG: Is this conversion needed for our system? Or, is this conversion already done by TPC-H?] 
  - [XY: needed by our system, clarified in the text]

---

For decimals, in PrivShare, we multiply them by 100 and add a large number (e.g. `9999999999.99 * 100`) to make sure it is positive, for dates, we convert them into the day number counting from the earliest possible date. Following the TPC-H requirement, we cover 14 consecutive years from `1990-01-01`. 

---

- [x] :apple: [TG: Again, are these conversions done by us? Also, a) The large number has to be subtracted out, right?, b) what if the starting date changes? Or, are we assuming append only?] 
  - [XY: yes by us, clarified in the text. a) yes, we need to subtract it out afterward, I will mention this in later aggregation sections. b) TPC-H requires a 14 year coverage, and we are following that standard. Clarified in the text. Also, in practice, there is the option to cover more dates with more bits.]

---

The conversion result looks like the following:

```csv
l_quantity_int,l_shipdate_int
1000000002699,1476
1000000000199,1433
1000000002599,1397
...
```

Then the problem becomes how to obliviously filter the records and sum the result in an efficient manner.