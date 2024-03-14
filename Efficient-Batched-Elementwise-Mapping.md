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

In the unoptimized protocol, only the first `m` values in `mapping` are masked then rotated to the required location. 
- In step 1 and 2, by expanding the mapping to occupy the full ciphertext (assuming `n` can be divided by `m`) and prepare all `m` possible rotations, we can cache all required mapping forms. Then no rotations is further required for positioning any required mapping value to any required ciphertext location.
- In step 3, 4, and 5, we construct proper masks to select useful slots from the rotations, multiply to apply the masks, and sum the masked rotations to get the final results.

Next, we start with examples to provide intuitions, then decribe the algorithm details.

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

For a database size `n` and mapping length `m`, where `n` can be divided by `m`, assume that the mapping occupies the first `m` slots in the ciphertext, and assume both `n` and `m` takes the form of `2^i` for simplicity:

1. **Expand the mapping**
    - `mapping_rot_0 = SUM i=0..(n/m) Rotate(mapping, -i * m)`
    - Note that in practice, it is faster to calculate this sum via folding, reducing the number of required addition operations to `log2(n/m)`:
      - `mapping += Rotate(mapping, - n/m)`
      - `mapping += Rotate(mapping, - 2 * n/m)`
      - `mapping += Rotate(mapping, - 4 * n/m)`
      - ...
      - `mapping += Rotate(mapping, - n / 2)`
      - `mapping_rot_0 = mapping`
2. **Apply rotations**
    - For `i=1..n/m`, `mapping_rot_i = Rotate(mapping_rot_0, - i * n/m)`
    - Note that in practice (for a single thread implementation), it is faster to always rotate the same (2-aligned) distance due because of the implementation of the rotation algorithm:
      - `mapping_rot_i = Rotate(mapping_rot_[i-1], - 1 * n/m)`
3. **Construct plaintext masks**
    - First, initialize a mask plaintext array `mask_0, mask_1, ..., mask_[n/m - 1]` to be full zero vectors with length `n`.
    - For each database record `r[i]`, consider its location `i` and value `r[i]`, we set
      - `mask_[ (r[i] - i) % m ][i] = 1`
    - After iterating through all database records, we have finished constructing proper masks to get all mapping results.
4. **Apply masks**
    - For `i=0..n/m`, `mapping_rot_i * = mask_i`
5. **Sum across masked rotations**
    - Calculate `result = SUM i=0..(n/m) mapping_rot_i`
    - In practice, balanced sum is helpful in saving noise budget, so instead of adding up all rotations sequentially, it is better to first get the sum of each two mappings, then each four, so on and so forth. 
      -  For `i=0..n/m/2`, `mapping_rot_[i*2] += mapping_rot_[i*2 + 1]`
      -  For `i=0..n/m/4`, `mapping_rot_[i*4] += mapping_rot_[i*4 + 2]`
      -  For `i=0..n/m/8`, `mapping_rot_[i*8] += mapping_rot_[i*8 + 4]`
      -  ...
      -  For `i=0..2`, `mapping_rot_[i*n/2] += mapping_rot_[i*n/2 + n/4]`
      -  `mapping_rot_0 += mapping_rot_[n/2]`
      -  `result = mapping_rot_0`

## Performance discussion

For the unoptimized protocol, we discussed earlier that for 8-bit elementwise with `n` = 2^14, `m` = 2^8, the server needs to process 
- 2^14 multiplications, 2^14 rotations, and 2^14 additions. 

For the optimized protocol, consider each step:
1. Expand the mapping 
    - requires `log2(n/m)` additions
2. Apply rotations
    - requires `m - 1` rotations
3. Construct plaintext masks
    - only plaintext operations are required, thus almost no cost
4. Apply masks
    - requires `m` plaintext-ciphertext multiplications
5. Sum across masked rotations
    - requires `log2(n/m) - 1` additions

In summary, here we provide tables to compare the performance

- Theoretical cost

|Protocol|Addition|Rotation|Multiplication|
|--|--|--|--|
|Unoptimized|`n`|`n`|`n`|
|Optimized  |`2 * log2(n/m) - 1`|`m - 1`|`m`|

- Actual cost assuming `n=2^14, m=2^8`

|Protocol|Addition|Rotation|Multiplication|
|--|-:|-:|-:|
|Unoptimized|16,384|16,384|16,384|
|Optimized  |11|255|256|

## Saving across database chunks

The rotation caching not only saves the number of operations required for processing a single database chunk, but also provides significant benefits when database size is larger than the batching size. Consider a database size `db.size = k * n`, as discussed in earlier sections, to apply elementwise mapping to such a database, we need to first chunk the database then run protocol on each chunk. While for the basic protocol, the cost grows linearly with `k`, with rotation caching, the first two steps in the algorithm can be reused across different chunks as long as the mapping is the same, resulting in huge computation saving for large databases. To illustrate, here we provide a revised theoretical cost analysis along with a concrete example of database with 1 million records.

- Theoretical cost for `k` database chunks

|Protocol|Addition|Rotation|Multiplication|
|--|--|--|--|
|Unoptimized|`k * n`|`k * n`|`k * n`|
|Optimized  |`(1 + k) * log2(n/m) - k`|`m - 1`|`k * m`|

- Actual cost assuming `n=2^14, m=2^8`, for a database with `2^20`, around 1 million records, `k=2^6`

|Protocol|Addition|Rotation|Multiplication|
|--|-:|-:|-:|
|Unoptimized|1,048,576|1,048,576|1,048,576|
|Optimized  |326|255|16,384|

Consider in practice, the rotation operation often takes more time than the plaintext multiplication, the optimized protocol results in huge saving.
