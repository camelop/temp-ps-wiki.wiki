Homomorphic encryption (HE) is the major cryptographic tool used to process private queries in PrivShare. To evaluate the query in a privacy-preserving manner, we need both addition and multiplication operations under encryption. Among existing schemes, the BFV scheme (see [[1]](https://eprint.iacr.org/2016/510), [[2]](https://eprint.iacr.org/2012/144)) provides the required functionality based on the hardness of Ring Learning with Errors (RLWE), while being more efficient than most traditional number-theoretic schemes. Specifically, we use the [SEAL variant](https://www.microsoft.com/en-us/research/uploads/prod/2017/11/sealmanual-2-3-1.pdf) of BFV for the implementation. To efficiently process large databases in a SIMD manner, we also leverage [the CRT Batching technique](http://sealcrypto.org/) that packs a matrix of integers into a single ciphertext. 

---

- [x] :apple:
  - [XY: revised the writing based on the comment]

[TG: Your argument on why SEAL is used is not convincing. Multiplicative homomorphism is also provided by El Gamal encryption. Also, it is not clear at this point in your description what processing multiple database records simultaneously means.

An alternative may be to just say that a) you will need both additions and (at least limited number of) multiplications, and that BFV provides that, and b) RLWE based schemes such as BFV are much more efficient that traditional number theoretic schemes. So you want to use them. You can also mention that these are quantum secure.

We can come back to this later. Not important right now.]

---

Next, we explain the functionalities provided by the scheme. The basic BFV scheme takes polynomials of limited degrees as its plaintext space. Since all the polynomials in our protocol use the encoding of CRT Batching, we assume all data takes the form of vectors during the homomorphic operations to simplify the discussion. Under this view, we organize the definition of the BFV scheme as follows.

> Quick note: In SEAL, the encoded polynomials actually represent $2 \times (n/2)$ matrices. Here we treat them as vectors of size $n$ to simplify the discussion.

Let $\lambda$ be the security parameter and let $n$ be the size of the vector. The BFV scheme includes the following algorithms:

- **KeyGen**$(\lambda) \rightarrow (pk(pk+ek+rk), sk)$: takes the security parameter $\lambda$ and generates a public key $pk$, a secret key $sk$, evaluation keys $ek$ for relinearizations, and Galois rotation keys $rk$. For simplicity, we use $pk$ to refer to the combination of $(pk, ek, rk)$ from now on. 

---
- [x] :apple: [TG: Would it be better to call rotation keys as rk?]
  - [XY] sure that might be easier to follow, replaced
---

- **Encrypt**$(pk, m) \rightarrow ct$: takes the security parameter $\lambda$ and a plaintext $m$ representing a vector of size $n$, computes the ciphertext $ct$.
- **Decrypt**$(sk, ct) \rightarrow m$: takes the secret key $sk$ and the ciphertext $ct$, recovers the plaintext $m$.
- **Negate**$(pk, ct_0) \rightarrow ct_1$: takes a ciphertext $ct_0$ and returns $ct_1$ that satisfies $\text{Decrypt}(sk, ct_1) = - \text{Decrypt}(sk, ct_0)$.
- **AddPlain**$(pk, ct_0, m_1) \rightarrow ct_2$: takes a ciphertext $ct_0$ and a vector $m_1$ of size $n$, outputs the sum $ct_2$. $\text{Decrypt}(sk, ct_2) = \text{Decrypt}(sk, ct_0) + m_1$.
- **Add**$(pk, ct_0, ct_1) \rightarrow ct_2$: takes two ciphertexts and calculates the sum $ct_2$ such that $\text{Decrypt}(sk, ct_2) = \text{Decrypt}(sk, ct_0) + \text{Decrypt}(sk, ct_1)$.
- **MultiplyPlain**$(pk, ct_0, m_1) \rightarrow ct_2$: takes a ciphertext $ct_0$ and a vector $m_1$ of size $n$, calculates the elementwise product $ct_2$ that satisfies $\text{Decrypt}(sk, ct_2) = \text{Decrypt}(sk, ct_0) \odot m_1$.
- **Multiply**$(pk(+ek), ct_0, ct_1) \rightarrow ct_2$: takes two ciphertexts and calculates the elementwise product $ct_2$, which satisfies $\text{Decrypt}(sk, ct_2) = \text{Decrypt}(sk, ct_0) \odot \text{Decrypt}(sk, ct_1)$. Evaluation keys are used to relinearize the output and maintain the same format as the input ciphertexts.
- **Rotate**$(pk(+rk), ct_0, s) \rightarrow ct_1$: uses Galois keys to cyclically rotate the vector encrypted in the input by an offset $s$, i.e., the $((k+s) \mod n)$’th element in the vector encrypted in input ciphertext $ct_0$ becomes the $k$’th element in the new vector encrypted by $ct_1$. 

> Quick note: In SEAL there are actually two types of rotations for the matrix of size $2 * (n/2)$: RotateRows and RotateColumns. RotateColumns switches two columns, while RotateRows cyclically rotates the rows by steps of a given number. Assisted by multiplications with masking vectors of 0s and 1s, these operations are functionally equivalent to the simplified version we described.
