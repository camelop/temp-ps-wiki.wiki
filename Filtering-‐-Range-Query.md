## Extending PIR-style retrieval to elementwise mapping

In previous sections, we explained how we can use PIR-style retrieval to achieve 8-bit equality check (method A). However, the building block could be extended to have a more general functionality. Specifically, assuming batched ciphertext with $n=2^8$
- Consider a list of 8-bit record values on the server: db = [r0, r1, ...]
- Consider a mapping sent by the client with 8-bit keys: mapping = Enc(v) (length: 256), where v=[v0, v1, ...]

Following the same procedure in method A, the server can compute
- result = Enc([v[r0], v[r1], ...]), where v[r0] is the r0'th value in the mapping being encrypted

---

- [x] :apple: [TG: I did not understand this notation. What does v[r0] mean?]
  - fixed the notation a bit

---

The operation can be summarized as applying elementwise mapping for the db vector. One can also think of the procedure as applying an arbitrary hidden function defined by the mapping to the original database. Under this view, one can construct many new interesting homomorphic operations in addition to PIR-style retrieval. For example,
- square: f([4, 2, 7, ...]) = Enc([16, 4, 49, ...])
- relu-like op, e.g. max(input, 10), where 10 is hidden: f([12, 5, 11]) = Enc([12, 10, 11, ...])
- get bit width: f([4, 2, 7, ...]) = Enc([3, 2, 3, ...]) 

Below we show that such a primitive helps construct not only equality checks but also range queries. 

For readers interested in how the other operations above are concretely done, as they are not directly relevant to the protocol here, please check later sections. 

---

[TG: The above is interesting. But two suggestions: 
1. Move this discussion to after discussing the range query.
2. Give a concrete example. It isn't immediately clear to me how this will work. Can you explain the square function with a concrete example?]

- [x] :apple:
  - In terms of moving it; actually, here we extend the idea from eq check, and it is helpful to introduce this before introducing the mapping in the range query. Also it might be harder to reintroduce the background later.
    - Given this situation, I'm adding an extra section to expand on this & added a transition par to smooth the discussion.

---

> Note that the output (the mapping result) is not limited to 8 bits. In practice, the bit width of the output is determined by the HE parameters instead of the protocol.

## 8-bit range query

Elementwise mapping can be used to construct 8-bit range queries. In 8-bit equality check `where col_a = 2` we construct the mapping to have only one slot with value 1 and all the other slots with value 0. In comparison, here, for range query `where col_a < v`, we set the first `v` slots to be value 1 and all the other slots with value 0. For example, for a server database:

```
rid,col_a
0,5
1,0
2,2
3,0
4,6 
```

For query:

```sql
where
  col_a < 3
```

Assuming batching with n=256,

|||
|--|--|
|Client sends|mapping = Enc([1,1,1,0,0,...])|

> Note that we make `n` to be the same as the size of the value range for the simplicity of the discussion. For larger input value range, we need either larger `n` or use multiple ciphertexts to store it. Also, note that here our example shows the "less than" form. For "greater than" queries like col_x > v, similarly we can set mapping = Enc([0,0,0,...0,1,1,...,1]). For 8-bit queries like `col_x > l AND col_x < r`, we can use a single elementwise mapping without AND operation to process it with mapping in the form Enc([0,0,...,0,1,1,...,1,0,0,...,0]). Queries with closed range such as `where col_x <= v` can be rewritten as `where col_x < v + 1` considering the integer data type.

The server applies the same procedure as in 8-bit equality check (method A). Here we only illustrate the example without repeating the protocol details.

```
(database, col_b omitted)
rid,col_a
0,5
1,0
2,2
3,0
4,6

==|where col_a < 3|==>

  (↓ mapping )       (↓ mask )             (↓ calculated offset )
  Enc[1,1,1,0,...] * [0,0,0,0,0,1,0,0,...], 5-0 )
+ Enc[1,1,1,0,...] * [1,0,0,0,0,0,0,0,...], 0-1 )
+ Enc[1,1,1,0,...] * [0,0,1,0,0,0,0,0,...], 2-2 )
+ Enc[1,1,1,0,...] * [1,0,0,0,0,0,0,0,...], 0-3 )
+ Enc[1,1,1,0,...] * [0,0,0,0,0,0,1,0,...], 6-4 )
= Enc([0,1,1,1,0,...])
```

Note that similar to method B for 8-bit equality check, we can also construct a comparator boolean circuit for 8-bit range queries. Because it has the same noise problem as the one in equality checks, here we omit the details.

## Range query on more bits

Supporting range queries on more bits is similar to supporting equality checks for more bits. The key idea is to combine 8-bit building blocks using boolean operations to construct equivalence. However, different from more-bit equality checks which uses 8-bit equality checks, more-bit range queries not only use 8-bit range queries but also 8-bit equality checks. Concretely, consider 16-bit comparison between the value |AB| where both A and B are 8-bit values and |AB| = $A \* 2^{8\*1} + B \* 2^{8\*0}$, and similarly value |CD|. 

```
    |AB| < |CD|
<=>
    A < C OR
   (A = C AND B < D)
```

Observe that the operations required are:
- two 8-bit range queries
- one 8-bit equality check
- one "OR" operation
- one "AND" operation

Similarly, one can construct more complicated comparison circuits for range queries on more bits. Here we provide an example of 32-bit comparison |ABCD| < |FGHI|. Two values are defined similar to above.

```
    |ABCD| < |EFGH|
<=> 
    |A < E| OR
    |A = E| AND
    ( |B < F| OR
      |B = F| AND
      ( |C < G| OR
        |C = G| AND |D < H|
      )
    )
```

