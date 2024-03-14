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

In the unoptimized protocol, only the first `m` values in `mapping` are masked then rotated to the required location. By expanding the mapping to occupy the full ciphertext (assuming `n` can be divided by `m`) and prepare all `m` possible rotations, we can cache all required mapping forms. Then no rotations is further required for positioning any required mapping value to any required ciphertext location.

### Examples

Consider a smaller `n=16, m=4` for a simple example, say we have 

```
mapping = Enc([0, 1, 4, 9, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0])  # calc x^2, only first 4 slots used
     db =     [0, 2, 2, 3, 0, 0, 1, 2, 2, 0, 2, 3, 2, 2, 2, 1]
```

If we prepare

```
mapping_rot_0 = Enc([0, 1, 4, 9, 0, 1, 4, 9, 0, 1, 4, 9, 0, 1, 4, 9])  # expand to full ciphertext
mapping_rot_1 = Enc([1, 4, 9, 0, 1, 4, 9, 0, 1, 4, 9, 0, 1, 4, 9, 0])  # rotated by 1
mapping_rot_2 = Enc([4, 9, 0, 1, 4, 9, 0, 1, 4, 9, 0, 1, 4, 9, 0, 1])  # rotated by 2
mapping_rot_3 = Enc([9, 0, 1, 4, 9, 0, 1, 4, 9, 0, 1, 4, 9, 0, 1, 4])  # rotated by 3
```

**Example.A** Then say for `db[6]` we need to calculate `mapping[db[6]] = mapping[1]` then move to `result[6]`, we only need to apply mask to pick `mapping_rot_3[6]` as follows

```
mapping_rot_3 = Enc([9, 0, 1, 4, 9, 0, 1, 4, 9, 0, 1, 4, 9, 0, 1, 4])
                                       ↑ apply mask to pick this
         mask =     [0, 0, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0, 0, 0, 0, 0]
```

**Example.B** Or say for `db[8]` we need to calculate `mapping[db[8]] = mapping[2]` then move to `result[8]`, we only need to apply mask to pick `mapping_rot_2[8]` as follows

```
mapping_rot_2 = Enc([4, 9, 0, 1, 4, 9, 0, 1, 4, 9, 0, 1, 4, 9, 0, 1])
                                             ↑ apply mask to pick this
         mask =     [0, 0, 0, 0, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0, 0, 0]
```

We can always find proper rotations no matter what value `db[i]` has, as for each slot, all possible mapping results are covered by different rotations. In the example, we can directly observe this by checking each column:

```
mapping_rot_0 = Enc([0, 1, 4, 9, 0, 1, 4, 9, 0, 1, 4, 9, 0, 1, 4, 9])
mapping_rot_1 = Enc([1, 4, 9, 0, 1, 4, 9, 0, 1, 4, 9, 0, 1, 4, 9, 0])
mapping_rot_2 = Enc([4, 9, 0, 1, 4, 9, 0, 1, 4, 9, 0, 1, 4, 9, 0, 1])
mapping_rot_3 = Enc([9, 0, 1, 4, 9, 0, 1, 4, 9, 0, 1, 4, 9, 0, 1, 4])
                     ↑  ↑  ↑  ... observe that every column covers mapping[0..4] 
```

**Example.C** Also, note that it is possible to process multiple database records with one mask. In example A, we see `db[6]` can be picked from `mapping_rot_3[6]`. If we also want to process `db[7]` to calculate `mapping[db[7]] = mapping[2]` then move to `result[7]`, we can modify the mask to also pick from `mapping_rot_3[7]`.
 
```
mapping_rot_3 = Enc([9, 0, 1, 4, 9, 0, 1, 4, 9, 0, 1, 4, 9, 0, 1, 4])
                                       ↑  ↑ apply mask to process both records
         mask =     [0, 0, 0, 0, 0, 0, 1, 1, 0, 0, 0, 0, 0, 0, 0, 0]
```

### Algorithm



## Performance discussion


# :construction: below to be revised

- Recap the simple protocols for filtering
- Give performance estimations under $n=14$ for $db.size=2^{14}$
- New algorithm:
  - Prepare the rotations first
    - Don't forget to mention cross-chunk caching opt
  - Carefully construct the plaintext "picker"
  - Result: constant rotation number (instead of linear to the db size)
