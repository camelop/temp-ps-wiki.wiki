The PrivShare aggregation protocol obliviously filters the database record by constructing encrypted indicator vectors.

# :construction: below to be revised

- In PIR, the client sends the indicator vector.
- In PrivShare, the client sends the encrypted query parameter, and then the server homomorphically computes the indicator vector

## Boolean combination of encrypted indicators
- NOT: NOT(c) = 1 - c
- AND: ciphertext multiplication AND(a, b) = a * b
- OR: OR(a, b) = NOT(AND(NOT(a), NOT(b))) = a + b - a * b

## 8-bit Equality check

```sql
where
   column_x = v
```

First, we discuss a simple case: for columns with fewer bits (e.g. 8 bits)

- **Method 1 - PIR-style retrieval**:
  - (first discuss simpler unbatched version, for understanding only)
  - Client sends Enc(m) where m = [0, 0, 0, ..., 0, 1, 0, ..., 0] (requires $n \ge 256$) and m[v] = 1
  - For a server with records db = [63, 71, 58, ...] where $0 \le db[i] \le 256$
```
indicator = Rotate( Rotate(Enc(m), 63) * [1, 0, 0, 0, ...] , 0)
          + Rotate( Rotate(Enc(m), 71) * [1, 0, 0, 0, ...] , -1)
          + Rotate( Rotate(Enc(m), 58) * [1, 0, 0, 0, ...] , -2)
```
  - Or, slightly faster
```
indicator = Rotate(Enc(m), 63-0) * [1, 0, 0, 0, ...]
          + Rotate(Enc(m), 71-1) * [0, 1, 0, 0, ...]
          + Rotate(Enc(m), 58-2) * [0, 0, 1, 0, ...]
```
- **Method 2 - bit circuit**:
  - Just discuss the unbatched version for simplicity
  - Client sends Enc[v >> 0 & 1], Enc[v >> 1 & 1], ... , Enc[v >> 8 & 1], which is the bit representation
  - For a server with records db = [63, 71, 58, ...] where $0 \le db[i] \le 256$
```
indicator[0] =  ( (63 >> 0 & 1) ? (1 - Enc[v >> 0 & 1]) : Enc[v >> 0 & 1] )
              * ( (63 >> 1 & 1) ? (1 - Enc[v >> 1 & 1]) : Enc[v >> 1 & 1] )
              * ( (63 >> 2 & 1) ? (1 - Enc[v >> 2 & 1]) : Enc[v >> 2 & 1] )
              * ...
indicator[1] =  ( (71 >> 0 & 1) ? (1 - Enc[v >> 0 & 1]) : Enc[v >> 0 & 1] )
              * ...
...
```
   - You can also batch this (for simplicity, omit the discussion)

## Equality check for more bits

For 16-bit and 32-bit equality check
- Problem with method 1: requires a very long vector to store 2^16, 2^32 encrypted values
- Problem with method 2: too many multiplication layers exceeding noise budget

Solution:
- Combine equality check with fewer bits with boolean operations (a combination of method 1 and method 2)
- For example, for 16-bit eq check
  - Run two 8-bit eq check with method 1
  - Use AND to connect them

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