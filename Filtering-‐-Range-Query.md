## Extending PIR-style retrieval to elementwise mapping

In previous sections, we explained how we can use PIR-style retrieval to achieve 8-bit equality check (method A). However, the building block could be extended to have a more general functionality. Specifically, assuming batched ciphertext with $n=2^8$
- Consider a list of 8-bit record values on the server: db = [r0, r1, ...]
- Consider a mapping sent by the client with 8-bit keys: mapping = Enc([v0, v1, ...]) (length: 256)

Following the same procedure in method A, the server can compute
- result = Enc([v[r0], v_[r1], ...])

The operation can be summarize as applying elementwise mapping for the db vector. One can also think of the procedure as applying an arbitrary hidden function defined by the mapping to the original database. Under this view, one can construct many new interesting homomorphic operations in addition to PIR-style retrieval. For example,
- calculating square: f([4, 2, 7, ...]) = Enc([16, 4, 49, ...])
- relu-like op, e.g. max(input, 10), where 10 is hidden: f([12, 5, 11]) = Enc([12, 10, 11, ...])
- get bit width: f([4, 2, 7, ...]) = Enc([3, 2, 3, ...]) 

> Note that the output (the mapping result) is not limited to 8 bits. In practice, the bit width of the output is determined by the HE parameters instead of the protocol.

# 8-bit range query

TODO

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