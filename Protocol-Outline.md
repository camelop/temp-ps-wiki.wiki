The PrivShare aggregation protocol follows a simple **one-round** structure. The client sends the query template in plaintext (assumed to be public) and the query parameters in ciphertext to the server. The server processes the query and then returns ciphertexts to the client. Finally, the client decrypts the ciphertext to learn the aggregation result. 

For the server to obliviously process the query, PrivShare includes two major steps:
- Filter the record: given a query with encrypted parameters, filter out irrelevant records in an oblivious way
- Aggregate the result: sum the relevant record to get the query result

## Private information retrieval (PIR)

PrivShare takes an approach similar to private information retrieval (PIR), which generates indicators representing whether the record is relevant. Here we provide an example to explain the basic idea of PIR. Assume a simple case that the server has $8$ records $v0, v1, ..., v7$ and assume a BFV batching vector size $n=1$ to discuss a non-batched version. To retrieve **$v5$**, the client sends $8$ ciphertexts:

|||
| --- | --- |
| Client sends | **Enc**$([0])$, **Enc**$([0])$, **Enc**$([0])$, **Enc**$([0])$, **Enc**$([0])$, **Enc**$([1])$, **Enc**$([0])$, **Enc**$([0])$ |

> For simplicity, we denote "**Encrypt**$(pk, [...])$" as "**Enc**$([...])$", where "[...]" is the plaintext vector.

Then, the server performs plaintext multiplications:

|||
| --- | --- |
| Server sends | **Enc**$([0])$ \* $v0$ + **Enc**$([0])$ \* $v1$ + **Enc**$([0])$ \* $v2$ + **Enc**$([0])$ \* $v3$ + **Enc**$([0])$ \* $v4$ + **Enc**$([1])$ \* $v5$ + **Enc**$([0])$ \* $v6$ + **Enc**$([0])$ \* $v7$ |
|| $=$ **Enc**$([0])$ + **Enc**$([0])$ + **Enc**$([0])$ + **Enc**$([0])$ + **Enc**$([0])$ + **Enc**$([v5])$ + **Enc**$([0])$ + **Enc**$([0])$ |
|| $=$ **Enc**$([v5])$ |

> For simplicity, here we use "+" to represent ciphertext addition and "*" to represent plaintext multiplication.

Then, the server sends the ciphertext back without knowing which record is returned. The client decrypts the result and then learns the value of $v5$.

## PIR under batching

As discussed in the preliminaries, we can use CRT batching to efficiently process the retrieval. Assume a BFV batching vector size $n=4$, by chunking the database into vectors, we can reorganize the above procedure as

|||
| --- | --- |
| Client sends | **Enc**$([0, 0, 0, 0])$, **Enc**$([0, 1, 0, 0])$ |
| Server sends | **Enc**$([0, 0, 0, 0])$ \* $[v0,v1,v2,v3]$ + **Enc**$([0, 1, 0, 0])$ \* $[v4,v5,v6,v7]$ |
| | $=$ **Enc**$([0, 0, 0, 0])$ + **Enc**$([0, v5, 0, 0])$ |
| | $=$ **Enc**$([0, v5, 0, 0])$ |

which saves the number of ciphertexts from the client. 

Note that the vectors "[0, 0, 0, 0]", "[0, 1, 0, 0]" represent the selection of relevant records, which we name as **indicator vectors**. We further name the encryption of such vectors the **encrypted indicator vectors**.

## Extension to aggregation query processing

To extend PIR to aggregation query processing, which is the target of PrivShare, we need to (1) extend indexing to filtering, and (2) add an aggregation step. 
- Different from indexing, filtering requires designs to process equality checks, range queries, and boolean combinations between multiple predicates. As the client does not have information about the database, it can only send information related to query parameters, thus the server requires more complicated homomorphic operations. 
- For aggregation, compared with retrieval, the server needs to add up multiple selected records. However, the value stored under encryption can only preserve certain bits. The additions between encrypted values are modular. As a result, when there is potential overflow, the final result becomes impossible to recover. Getting precise results requires overflow prevention, which requires further designs.

---

- [x] :apple: [TG: I did not understand what limited value bit number means.]
  - [XY: expand the description a bit.]

---

Next, we explain the PrivShare designs in these two aspects in detail.
