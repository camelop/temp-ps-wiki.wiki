
# :construction: below to be revised

## 8-bit Range query

- Discussion: similar to method 1 and method 2

## Range query for more bits

- Similar idea of combining method 1 and method 2, but the boolean combination is more complicated
```
AB > CD
<=>
A > C
OR
A = C AND B > D
```
- As a result, range queries for more bits involve both 8-bit eq checks and 8-bit range queries.