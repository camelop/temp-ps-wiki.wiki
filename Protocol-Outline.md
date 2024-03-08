To obliviously process the query, PrivShare includes two major steps:
- Filter the record: given a query with encrypted parameters, filter out irrelevant records in an oblivious way
- Aggregate the result: sum the relevant record to get the query result

## Private information retrieval (PIR)

To filter the record, PrivShare takes an approach that is similar to private information retrieval (PIR), which is to generate indicators representing whether the record is relevant. Here we provide an example to explain the basic idea of PIR. Assume a simple case that the server has $8$ records $v_0, v_1, ..., v_7$ and assume a BFV batching vector size $n=1$ to discuss a non-batched version. To retrieve **$v_5$**, the client sends $8$ ciphertexts:

|||
| --- | --- |
| Client sends | **Enc**$([0])$, **Enc**$([0])$, **Enc**$([0])$, **Enc**$([0])$, **Enc**$([0])$, **Enc**$([1])$, **Enc**$([0])$, **Enc**$([0])$ |

> For simplicity, we denote "**Encrypt**$(pk, [...])$" as "**Enc**$([...])$", where "[...]" is the plaintext vector.

Then, the server performs plaintext multiplications:

|||
| --- | --- |
| Server sends | **Enc**$([0])$ * v0, **Enc**$([0])$ * v1, **Enc**$([0])$ * v2, **Enc**$([0])$ * v3, **Enc**$([0])$ * v4, **Enc**$([1])$ * v5, **Enc**$([0])$ * v6, **Enc**$([0])$ * v7 |
|| $=$ **Enc**$([0])$, **Enc**$([0])$, **Enc**$([0])$, **Enc**$([0])$, **Enc**$([0])$, **Enc**$([v5])$, **Enc**$([0])$, **Enc**$([0])$ |

> For simplicity, here we use "*" here to represent plaintext multiplication.

Then, the server sends these ciphertexts back (without knowing which record is returned). The client decrypts the result then learns the value of $v5$.

## PIR under batching

As discussed in the preliminaries, we can use CRT batching to efficiently process the retrieval procedure. Assume a BFV batching vector size $n=4$, we can reorganize the above procedure as

|||
| --- | --- |
| Client sends | **Enc**$([0, 0, 0, 0])$, **Enc**$([0, 1, 0, 0])$ |
| Server sends | **Enc**$([0, 0, 0, 0])$ \* [$v0$, $v1$, $v2$, $v3$], **Enc**$([0, 1, 0, 0])$ \* [$v4$, $v5$, $v6$, $v7$]|
| | $=$ **Enc**$([0, 0, 0, 0])$, **Enc**$([0, v5, 0, 0])$ |
