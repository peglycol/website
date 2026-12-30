---
title: "crypto/vigexor"
description: ""
date: 2026-12-30
order: 1
tags:
  - cybersecurity
  - ctf
image: ""
authors:
  - peglycol
---

## Introduction

This challenge was written by AVDestroyer. The flavor text is "Vigenere Cipher is insecure. Maybe I can fix it by using XOR?"

## Analyzing the Code

We are given `chall.py`:

```python {6}
key = 'REDACTED'
flag = 'cyber{REDACTED}'

output = b''
for i in range(len(flag)):
    output += (ord(key[i % 6]) ^ ord(flag[i])).to_bytes(1,"little")

print(output.hex())
# 202b3b3526343b622b0f653c1c62373c2d1030613a25267c1c6237336732
```

We can infer that the comment in the last line is the output of the program when `flag` contains the correct flag.

The variable `output` is a byte string that is appended to for each character in the flag. To see how `output` is produced, we will examine the appended content on line 6.

The code XORs `ord(key[i % 6])` with `ord(flag[i])`. In words, it XORs the [Unicode value of the character](https://docs.python.org/3/builtins/functions.html#ord) at index `i` mod 6 in `key` with the Unicode value of the character at index `i` in `flag`. This tells us that one byte in `output` corresponds to one character in each `key` and `flag`. Then, `.to_bytes(1,"little")` [converts](https://docs.python.org/3/builtins/stdtypes.html#int.to_bytes) the result from an int to a [byte](https://docs.python.org/3/builtins/stdtypes.html#bytes), matching with `output`'s type. The little endian argument doesn't matter here because we only have one byte.

We notice that the code indexes into `key` with `i % 6`. This suggests that `key` is six characters long. We also notice that the first six characters of flag are known.

Given the above, how do we find the rest of `flag`?

## Reversing XOR

For simplicity, let us write our XOR expression as `output[i] = key[i % 6] ^ flag[i]` for each iteration `0 <= i < len(flag)` (we implicitly index into arrays of integers representing characters).

With XOR properties, we can use the known `output` and `flag[0:6]` to solve for the unknown `key`. Then, we can use the known `output` and `key` to solve for the unknown `flag[6:]`.

Recall XOR properties:

> - A ^ A = 0
> - 0 ^ A = A
> - XOR is associative
> - XOR is commutative

Solving for `key[i % 6]` when `0 <= i < 6`,
```python showLineNumbers=false
output[i] = key[i % 6] ^ flag[i]
output[i] ^ flag[i] = key[i % 6] ^ flag[i] ^ flag[i]
output[i] ^ flag[i] = key[i % 6] ^ 0
key[i % 6] = output[i] ^ flag[i]
```

Similarly, solving for `flag[i]` when `6 <= i < len(flag)`,
```python showLineNumbers=false
flag[i] = output[i] ^ key[i % 6]
```

We won't have to go through this same derivation again if we just remember that XOR is its own inverse.

## Scripting the Solve

When implementing our equations above, we need to make sure the types of our operands match our operations. Essentially, we are reversing the operations in `chall.py`.

First, we are given `output` in hex, but we need to split it into ints representing characters to use with XOR. To get the printed output of `chall.py`, integers are first converted into bytes, then the combined bytes are converted into hex. So, in order to get `output[i]` as an integer, we convert the given hex to bytes, then convert each byte into an integer:

```python
output = bytes.fromhex("202b3b3526343b622b0f653c1c62373c2d1030613a25267c1c6237336732")
output[i] # finds ith byte as an integer
```

Next, we have `flag[0:6]` as a string, so we need to convert each char to an int with `ord`. For convenience, we want `key` as a string, so we convert the XOR result back to a char with `chr`. Looping for `0 <= i < 6`, we get

```python
output = bytes.fromhex("202b3b3526343b622b0f653c1c62373c2d1030613a25267c1c6237336732")
flag = "cyber{"
key = ""

for i in range(0, 6): 
    key += chr(ord(flag[i % 6]) ^ output[i])
print(key)
```

which tells us that the `key` is `CRYPTO`. Finally, we just repeat the same equation with our new inputs and `i` interval. This is the final script:

```python
output = bytes.fromhex("202b3b3526343b622b0f653c1c62373c2d1030613a25267c1c6237336732")
flag = "cyber{"
key = ""

for i in range(0, 6): 
    key += chr(ord(flag[i % 6]) ^ output[i])
print(key)

for i in range(6, len(output)): 
    flag += chr(ord(key[i % 6]) ^ output[i])
print(flag)
```

We get the flag `cyber{x0r_1s_0nly_s3cur3_0nc3}`. 

### Blooper

Unfortunately, my mediocre implementation skills began showing through with this one. Here is my initial working attempt to find the key (with some renamed variables):

```python
output = "202b3b3526343b622b0f653c1c62373c2d1030613a25267c1c6237336732"
flag = "cyber{"
key = ""
j = 0

# len(output) should be 12
for i in range(0, len(output), 2):
    key += chr(ord(flag[j % 6]) ^ int(output[i:i+2], 16))
    j += 1
print(key)
```

I ran into a few bugs while writing this. First, the given output is in hex, so every two (rather than one) elements is in one byte. To fix this, I changed `range` to step by 2, and `output[i]` to `output[i:i+2]`.

However, after changing that, I was still using the same index `i` for both `flag` and `output`, even though the step size was different. So, I had to add another variable `j` to index through `flag` separately.

I went back and cleaned it up by following the original `chall.py` more closely, ending up with the implementation described in [Scripting the Solve](#vigexor-scripting-the-solve).