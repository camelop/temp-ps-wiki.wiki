In the aggregation step of the protocol, the server reduces multiple ciphertexts into one. Here we describe a new merging algorithm that improves efficiency. 

## Naive approach

When using homomorphic encryption to process aggregations of ciphertexts, a common practice involves two steps: (1) summing up the values in one CRT-batched ciphertext using rotations and additions, and (2) reduce the aggregated multiple ciphertexts into a single ciphertext for return while keeping the sum value for each original ciphertext separate.
While sequential executing these two steps is direct and natural, we show by carefully designing an algorithm that merges two steps together, we can save 80% total computation time.

Concretely, assume for input we have `n = 2^s` ciphertexts, each encrypts a vector `V_i` that contains `2^t` slots, with `s <= t`. This usually represents a input database that contains `2^s * 2^t` entries in `2^s` groups. The goal is to get a single ciphertext that encrypts the vector `V_ans` with slots encrypting the sum of `V_i`, such that `V_ans[i] = \Sigma V_i`.

As a direct approach, to get the sum of a single input ciphertext `\Sigma V_i`, the following algorithm requires `t` rotations and `t` additions. The resulting ciphertext encrypts a vector `V_i'` where each slot in `V_i'` is equal to the required sum. Processing `n` such ciphertexts requires `n * t` rotations and `n * t` additions in total. Then to merge multiple ciphertexts into one, the algorithm below requires `n` plaintext-ciphertext multiplications for masking and `n` additions. Combined together, the direct approach requires `n` plaintext-ciphertext multiplications, `n * t` rotations, and `n * (t + 1)` additions.

The sum algorithm:
```rust
input -> x
for i in 0..t:
    x += rotate(x, 2^i)
output -> x
```

The merge algorithm:
```rust
input -> (list) xs
ans = 0
for i in 0..xs.size():
    x = xs[i]
    mask = <vector of 0>
    mask[i] = 1
    ans += plain_cipher_mult(x, mask)
output -> ans
```

## Combining self-reduction and multi-cipher reduction

However, while it is natural to separate two steps, there is a significant waste of computation during the self-addition of the single ciphertext in the first step. Particularly, during the `i'th` iteration of the loop, the addition between `2^(t-i-1)` values inside the ciphertext are actually repeated `2^i` times. To avoid such waste, we propose a new algorithm combining two steps together to reduce the overall computation cost.

Our new algorithm:
```rust
input -> (list) xs
for i in 0..t:
    for j in 0..xs.size():
        xs[j] += rotate(xs[j], 2^i * (-1) ^ (j & 1))
    mask0 = <vector of 0>
    mask1 = <vector of 0>
    for j in 0..mask0.size():
        mask0[j] = ~ (j & (1 << i))
        mask1[j] = j & (1 << i)
    new_xs = <empty vector>
    for j in 0..xs.size().step(2):
        x0 = xs[j]
        if j + 1 == xs:
            new_xs.push(x0)
            break
        x1 = xs[j+1]
        masked_x0 = plain_cipher_mult(x0, mask0)
        masked_x1 = plain_cipher_mult(x1, mask1)
        new_x = masked_x0 + masked_x1
        new_xs.push(new_x)
    xs = new_xs
ans = xs[0]
output -> ans
```

As shown above, the new algorithm combines two steps by merging ciphertexts and values inside the ciphertext simultaneously, avoiding the repetition mentioned earlier. For time complexity analysis, in each round the size of ciphertexts is reduced by half, and `1` rotation, `2` addition, and `1` multiplication are applied to each ciphertext. In total, the new algorithm requires `2 * n` plaintext-ciphertext multiplications, `2 * n` rotations, and `4 * n` additions, with a small constant difference caused by division remainder. 

While the complexity for rotations and additions has been significantly reduced, the number of multiplication required is double. In practice, the rotation is often as time-consuming as plaintext multiplication, thus the overall saving is still huge. Concretely, for a default polynomial size `t=14` and a single-core of AWS `c6i` instance:

| Op | Time (ms) |
| --- | --- |
| Plaintext Mult | 8.95 |
| Rotation | 21.33 | 
| Addition | 0.65 |

Omitting the common factor `n`, this suggest a saving of about 80%.

```
8.95+21.33*14+0.65*15=317.32
8.95*2+21.33*2+0.65*4=63.16
63.16/317.32=0.199
```

## Algorithm demonstration

Here we also provide an example to demonstrate the use of the new algorithm.

> `x` in the demo denotes values that are not important.

```rust
[11 12 13 14]
[21 22 23 24]
[31 32 33 34]
[41 42 43 44]
-- sum (offset +-2^0) -->
[11+12 x 13+14 x] *
[x 21+22 x 23+24] #
[31+32 x 33+34 x] *
[x 41+42 x 43+44] #
-- mask (seqlen 2^0)-->
[11+12 0 13+14 0]
[0 21+22 0 23+24] 
[31+32 0 33+34 0]
[0 41+42 0 43+44]
-- reduce -->
[11+12 21+22 13+14 23+24]
[31+32 41+42 33+34 43+44]
-- sum (offset +-2^1) -->
[11+12+13+14 21+22+23+24 x x]
[x x 31+32+33+34 41+42+43+44]
-- mask (seqlen 2^1)-->
[11+12+13+14 21+22+23+24 0 0]
[0 0 31+32+33+34 41+42+43+44]
-- reduce -->
[11+12+13+14 21+22+23+24 31+32+33+34 41+42+43+44]
```

## Noise budget tradeoff

While the new algorithm overall improves the efficiency, it is worth noting that the consecutive multiplications consume significantly more noise budget than the naive approach.

In practice, one may combine the naive algorithm and the optimized algorithm by running the optimized algorithm for the first few steps, and then the naive algorithm to make sure the noise budget is not used up in the end.