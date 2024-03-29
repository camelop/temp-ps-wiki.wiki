After the filtering step, the server now has encrypted indicator vectors that represent which database records are selected. The next step is to, depending on which aggregation operator is specified, aggregate the values in the required columns under the encryption. In PrivShare, we mainly focus on two types of queries: `COUNT` and `SUM`. In our setting,
- The `COUNT` query returns how many records are selected for the given predicates, without referring to a specific column.
- The `SUM` query specifies a column or a formula to be aggregated.

Here we first consider the simplest case, when an existing column rather than a formula is used for the aggregation.

Note that the aggregation under encryption presents a challenge due to the field used for homomorphic operations. With CRT-batching, each slot in the encrypted vector can only preserve a limited number of bits. In practice, for an encrypted message $Enc(m)$ used in PrivShare with the default parameter, we have $0 \le m[i] < 163841$ where $0 \le i < 2^{14} $. This suggests each slot can hold `17` bits of information.

## COUNT query

In a COUNT query, the server adds up the encrypted indicators to see how many values are selected. 

> Note: By default, PrivShare does not support the `UNIQUE` constraint. However, one may support it with the existing protocol by preprocessing the database.

To explain with an example, say we have an encrypted indicator vector with 8 slots:

```
[1 0 0 1 0 0 1 0]
```

The goal is to merge the indicators into a single value in one slot:

```
=>
[3 0 0 0 0 0 0 0]
```

Such merging is important when the database is large and multiple encrypted indicator vectors need to be merged before sent back.

To support this operation, we use rotation operations along with multiplications for masking.

```
rot0:  [1 0 0 1 0 0 1 0]
rot1: +[0 0 1 0 0 1 0 1]
rot2: +[0 1 0 0 1 0 1 0]
rot3: +[1 0 0 1 0 1 0 0]
rot4: +[0 0 1 0 1 0 0 1]
rot5: +[0 1 0 1 0 0 1 0]
rot6: +[1 0 1 0 0 1 0 0]
rot7: +[0 1 0 0 1 0 0 1]
     = [3 3 3 3 3 3 3 3]

result =  [3 3 3 3 3 3 3 3]
         *[1 0 0 0 0 0 0 0]
       =  [3 0 0 0 0 0 0 0]
```

Then, for multiple ciphertexts computed from different chunks of the database, we need to merge them into a single ciphertext before returning to the client. 

```
[3 0 0 0 0 0 0 0]
[4 0 0 0 0 0 0 0]
=>
7
```

A naive approach is to directly add up the ciphertext. However, the problem with such an approach is that it will cause potential overflow when there are many chunks. Concretely:
- It is fine to add up values in the same ciphertext in one slot because we have $2^{14}$ binary values in one ciphertext, and the size of the field is larger than $2^{17}$, $2^{14} < 2^{17}$.
- It is fine to add up $2^3$ aggregated ciphertexts as $2^{14} * 2^3 <= 2^{17}$, and the field size is larger than $2^{17}$.
- However, when there are more chunks than $2^3$, we need to prevent overflow in one slot.

As a result, in PrivShare, instead of directly adding up the ciphertext, we use rotations and additions to merge the results.

```
[3 0 0 0 0 0 0 0]
[4 0 0 0 0 0 0 0]  # rot -1
=>
[3 4 0 0 0 0 0 0]  
```

Then the client can decrypt the returned ciphertext and add up the value to get the final result.

## SUM query

To sum the selected values for a certain column, the simplest solution is to run plaintext multiplications between the plaintext database and the ciphertext encrypted indicator vector. For example, for the database ```[11 22 33 44 55 66 77 88]``` and the encrypted indicator ```[1 0 0 1 0 0 1 0]```, we first run plaintext multiplication:

```
      [11 22 33 44 55 66 77 88]
* Enc([1  0  0  1  0  0  1  0 ])
= Enc([11 0  0  44 0  0  77 0 ])
```

Then similar to the COUNT query, we use rotations to merge the results into a single slot.

```

Enc([11 0  0  44 0  0  77 0 ])
=>
Enc([132 0 0  0  0  0  0  0 ])
```

However, different from the COUNT query which adds up binary indicator values, the SUM query requires more careful designs and consideration for the database column being processed. For example, the decimal in TPC-H takes 42 bits while our encryption scheme can only handle $2^{17}$ bits in one ciphertext slot. If we use the above algorithm, there will be overflows that make the final result unrecoverable. 

```
      [1000000002699 ...]
* Enc([1  ...])
= Enc([63701 ...])
```

To address this challenge, PrivShare decomposes the 42-bit database values into its octal representation, handling 3 bits each time. Since $2^3 * 2^{14} <= 2^{17}$, we can guarantee no overflow when aggregating within a single ciphertext. To recover the original sum, PrivShare runs multiple octal SUM queries simultaneously and marks the order of the results in the returned ciphertext. The client can recover the original sum by treating the results as the octal decomposition.

To explain with a concrete example with an 8-bit value, PrivShare breaks the record into 3 pieces, then run 3 SUM queries separately and mark the result order.
  - For $42_{10}=52_8$, $151_{10}=227_8$, $19_{10}=23_8$:

```
 42: 0 5 2
151: 2 2 7
 19: 0 2 3
SUM: 2 9 12 (returned from the server)
Result = 2*8^2 + 9*8^1 + 12*8^0 = 212 = 42+151+19
```

## SUM with signed values

Note that, if the signed value is converted to unsigned during preprocessing, the server also needs to run a CNT query for the same predicate. In this way, the client can cancel the effect of addition on their end. For example, if the server aggregates three selected records:

```
27.0
2.0
26.0
```

which are converted to unsigned integers with `f: (x + 9999999999.99) * 100`

```
1000000002699
1000000000199
1000000002599
```

The client receives:

```
SUM = 3000000005497
CNT = 3
```

Then the client can locally recover the results by

```
3000000005497/100 - 3 * 9999999999.99 
= 55.0 
= 27.0 + 2.0 + 26.0
```
