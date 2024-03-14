In earlier sections, we introduce our elementwise mapping protocol construction for equality checks and range queries. Here we first provide a short recap. Note that for the discussion of performance, we specify the batching size `n` (e.g. $2^14$ in practice) to be the same as the db size. In practice, `n` is often significantly larger than the mapping size, denoted as `m` here (e.g. $2^8$ for one 8-bit mapping), so the mapping ciphertext are often only partially occupied from a given offset.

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

# :construction: below to be revised

- Recap the simple protocols for filtering
- Give performance estimations under $n=14$ for $db.size=2^{14}$
- New algorithm:
  - Prepare the rotations first
    - Don't forget to mention cross-chunk caching opt
  - Carefully construct the plaintext "picker"
  - Result: constant rotation number (instead of linear to the db size)
