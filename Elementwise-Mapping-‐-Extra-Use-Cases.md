In earlier sections, we introduce the elementwise mapping operation and show a few extra use cases:
- square: f([4, 2, 7, ...]) = Enc([16, 4, 49, ...])
- relu-like op, e.g. max(input, 10), where 10 is hidden: f([12, 5, 11]) = Enc([12, 10, 11, ...])
- get bit width: f([4, 2, 7, ...]) = Enc([3, 2, 3, ...]) 

Here we provide a more concrete discussion.

- Square op
  - Mapping: mapping=Enc(v), where v=[0,1,4,9,...,255^2]
- Relu-like op: max(input, x)
  - Mapping: mapping=Enc(v), where v=[x,x,x,...,x,x+1,x+2,...], with v[i] = x if i <= x, else i 
- Bit width Op
  - Mapping: mapping=Enc(v), where v=[0, 1, 2, 2, 3, 3, 3, 3, ...], with v[i] = bit width of i

Note that the input range here is limited by the size of the encrypted mapping.

While we have discussed the implementation in earlier sections, here we provide an example of square operation for the demonstration purpose. 

For 

```
Input:
4,2,7,...

==|map x: x^2|==>

  Rotate( Rotate(Enc[0,1,4,9,16,25,36,49,...], 4) * [1,0,0,0,0,0,0,0,...], -0 )  # result: Enc[16,0,0,...]
+ Rotate( Rotate(Enc[0,1,4,9,16,25,36,49,...], 2) * [1,0,0,0,0,0,0,0,...], -1 )  # result: Enc[0,4,0,...]
+ Rotate( Rotate(Enc[0,1,4,9,16,25,36,49,...], 7) * [1,0,0,0,0,0,0,0,...], -2 )  # result: Enc[0,0,49,...]
= Enc([16,4,49,...])
```

Note that the same optimizations to reduce rotation operations discussed in earlier sections also work here.

> "Why not just calculate the square in plaintext?" The key idea here is that the mapping function to be applied can be hidden from the server. For example, it is possible for the client to ask the server to compute either square or bit width, but refuse to tell which computation is performed. Similarly, the client can also run a max(input, x) function with x hidden. 
