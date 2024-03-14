In earlier sections, we introduce our elementwise mapping protocol construction for equality checks and range queries. Here we first provide a short recap. Note that for the discussion of performance, we specify the batching size `n` (e.g. $2^{14}$ in practice) to be the same as the db size. In practice, `n` is often significantly larger than the mapping size, denoted as `m` here (e.g. $2^8$ for one 8-bit mapping), so the mapping ciphertext are often only partially occupied from a given offset.

> Note: because the batching size is many times larger than the mapping size, in practice, to save communication cost, we can put multiple mappings into the same ciphertext, use offsets to index different regions, and use multiplications to mask out the required part.

```
(Database)
rid,col_a
...
```

|||
|--|--|
|Client provides| a mapping sent by the client with 8-bit keys: mapping = Enc([v0, v1, ...]) |
|Server provides| a list of 8-bit record values on the server: db = [r0, r1, ...] |
|Server computes| result = Enc([v[r0], v[r1], ...]) |

To achieve this, the server processes each database record following the protocol:
- Use multiplication to mask out irrelevant records (mask is a plaintext vector initialized with `n` zeros):
  - `mask[record.col_a] = 1`
  - `current = mapping * mask`
- Rotate the record to its location in the original database calculating the offset
  - `current = Rotate(current, record.col_a - record.id)`
- Add it to the result ciphertext (initialize the result ciphertext to be encryption of all zeros)
  - `result += current`

For a database with 2^14 records, the required amount of multiplications and rotations is huge, resulting in slow computation. Specifically, it requires 2^14 multiplications, 2^14 rotations, and 2^14 additions.

> Here again, we assume the database size to be the same as the batching size for the simplicity of the calculation. 

## Rotation caching

Observe that all the rotations are applied to the masked mapping, because there only only `m` slots used in the mapping, there are only `m` different possible rotations rather than `n`. If we can preprocess to cache these different rotations and reuse them for different database record, we can reduce the required rotations from `n` to `m`. Also observe that, it is possible to apply masking for multiple records together in a batched way. Then, the number of multiplication operations is also reduced.

Following the above idea, we describe one core optimized algorithm for efficient batched elementwise mapping in the PrivShare protocol. Reusing the above definitions for `db` in plaintext and `mapping` in ciphertext, the server takes the following steps:
1. Expand the mapping 
2. Apply rotations
3. Construct plaintext masks
4. Apply masks
5. Sum across masked rotations

### Prepare rotations (step 1 and 2)

In the unoptimized protocol, only the first `m` values in `mapping` are masked then rotated to the required location.

### Multi-record masking (step 3, 4, and 5)



## Performance discussion


# :construction: below to be revised

- Recap the simple protocols for filtering
- Give performance estimations under $n=14$ for $db.size=2^{14}$
- New algorithm:
  - Prepare the rotations first
    - Don't forget to mention cross-chunk caching opt
  - Carefully construct the plaintext "picker"
  - Result: constant rotation number (instead of linear to the db size)
