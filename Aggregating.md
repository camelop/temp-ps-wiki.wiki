# :construction: below to be revised

- Basic limitation: CRT-batching results in a small field for slots in the message vector, in practice, for Enc(m), we have $0 \le m[i] < 2^{17}$ where $0 \le i < 2^{14} $.

# COUNT query

- Rotate and add each ciphertext of the indicator vector into value in one slot
```
[1 0 0 1 0 0 1 0]
=>
[3 0 0 0 0 0 0 0]
```
- How: use rotation and masking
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
```
- Then
```
result =  [3 3 3 3 3 3 3 3]
         *[1 0 0 0 0 0 0 0]
       =  [3 0 0 0 0 0 0 0]
```
- Then, for multiple ciphertexts computed from the whole database
```
[3 0 0 0 0 0 0 0]
[4 0 0 0 0 0 0 0]
=>
[3 4 0 0 0 0 0 0]  
```
- Numerical analysis
  - It is fine to add up values in the same ciphertext in one slot because $2^{14} < 2^{17}$.
  - In this way, we can merge 2^14 ciphertexts into one ciphertext.
  - We can further save the space by merging the result of each $2^3$ ciphertext if the space is not enough.

# SUM query

- One needs to consider the bit number of the field. For example, for a decimal that takes 42 bits, if directly using plaintext multiplications, the value in the ciphertext will overflow, leading to an unrecoverable result.
- Solution: handle the oct/3-bit representation each time
  - e.g. to aggregate an 8-bit value, break the record into 3 pieces, then run 3 SUM queries separately and mark the result order. 
  - For $42_{10}=52_8$, $151_{10}=227_8$, $19_{10}=23_8$:
```
 42: 0 5 2
151: 2 2 7
 19: 0 2 3
SUM: 2 9 12 (returned from the server)
Result = 2*8^2 + 9*8^1 + 12*8^0 = 212 = 42+151+19
```
- Reason: Each slot 3-bit, 2^14 records $\Rightarrow$ $2^3 * 2^{14} \le 2^{17}$, no overflow when adding up all values in the same ciphertext into one slot.