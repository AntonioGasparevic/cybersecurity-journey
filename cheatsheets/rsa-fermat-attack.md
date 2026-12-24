# RSA – Fermat Factorisation Attack

## RSA basics

RSA uses a key pair:
- **public key** `(n, e)` – for encryption, known to everyone
- **private key** `d` – for decryption, kept secret

The core number `n` is the product of **two large primes**: `n = p × q`.

RSA's whole security rests on one assumption: **factoring `n` back into `p` and
`q` is practically impossible** for large primes. Multiplying is easy, splitting
is extremely hard.

## Attack goal

If you recover `p` and `q`, you can compute the private key yourself:

**factor `n` → get `p`, `q` → compute `d` → private key cracked.**

## Fermat factorisation (works only when p and q are close)

Factoring is normally infeasible, **but** if `p` and `q` were generated too close
together, Fermat's method is fast. It uses the difference of two squares (third
binomial formula):

```
n = a² - b² = (a - b)(a + b)
```

So if `n` can be written as a difference of two squares, `(a-b)` and `(a+b)` are
the factors `p` and `q`.

Rearranged: `b² = a² - n`. Find an `a` where `a² - n` is a perfect square.

**Algorithm:**
1. Start with `a = ceil(√n)` (square root rounded **up**). Rounding up ensures
   `a² ≥ n`, so `b² = a² - n` is not negative (you can't take the root of a
   negative number).
2. Compute `b² = a² - n`.
3. Is `b²` a perfect square? **Yes** → done, `b = √(b²)`. **No** → `a = a + 1`,
   back to step 2.

Then:
```
p = a - b
q = a + b
```

### Worked example (n = 143)
- `√143 ≈ 11.96` → `a = 12`
- `b² = 12² - 143 = 144 - 143 = 1` → perfect square, `b = 1`
- `p = 12 - 1 = 11`, `q = 12 + 1 = 13`  (check: 11 × 13 = 143)

One step, because 11 and 13 are close.

## Computing the private key d

1. **Euler's totient:**
```
φ(n) = (p - 1)(q - 1)
```
Example: `(11-1)(13-1) = 10 × 12 = 120`.

2. **`d` is the modular inverse of `e` mod φ(n):**
```
e × d ≡ 1 (mod φ(n))
```
`e` is the public exponent (often 65537). Example with `e = 7`: `d = 103`,
because `7 × 103 = 721 = 6 × 120 + 1` (remainder 1).

In practice computed with the Extended Euclidean Algorithm or a Python script,
not by hand.

## Why it only works for close primes

The solution sits at `a = (p + q) / 2`, the midpoint between the primes. The
search starts at `√n` and climbs by 1 each step.
- Close primes → midpoint is near `√n` → few steps → cracked in seconds.
- Far-apart primes → midpoint far from `√n` → astronomically many steps → infeasible.

## Security lesson

RSA itself is **not** broken. This attack only works when the key was **generated
badly** (primes too close). Same recurring theme as weak passwords or wrong file
permissions: the maths holds, the **implementation** fails.
