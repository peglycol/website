---
title: "RSA and Attacks (In Progress)"
description: ""
date: 0000-00-00
authors:
  - peglycol
image: ./assets/banner.png
tags:
  - cybersecurity
  - ctf
---

Here is a high-level overview of [RSA](https://en.wikipedia.org/wiki/RSA_cryptosystem):
- choose two secret large primes $p$ and $q$
- compute $\phi(n) = (p - 1)(q - 1)$
- for the public keys, choose $e$ and compute $n = pq$
- for the private key, compute $d = e^{-1} \bmod {\phi(n)}$
- to encrypt plaintext $p$, compute $p^e \bmod n$
- to decrypt ciphertext $c$, compute $c^d \bmod n$

Outline

unfortunate primes
- small primes (inferius prime)
- one prime (monoprime)
- using the same prime (square eyes)
- many primes (manyprime)
- close primes (author Kenneth, eggcellent-final)
  - p and q differ by 2 (author kyle, intimate-primes)
- partial knowledge of prime factor: coppersmith

unfortunate e
- multiple exponents with same modulus (big e)

unfortunate d
