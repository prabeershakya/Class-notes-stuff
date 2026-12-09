Shift Cipher 

Encrypt
cipher_text = (x + k) mod n

Decrypt
Cipher_text = (x-k) mod n

# Steam cipher

A **stream cipher** is a type of encryption algorithm that encrypts data **one small piece at a time**, usually **one bit or one byte at a time**, instead of encrypting a fixed-size block.

## Simple Idea

Suppose we have:

```text
Plaintext:   HELLO
Keystream:   KX7P2
```


# Random Number Generation

* True RNG (TRNG)
* Pseudo RNG (PRNG)
* Cryptographic Secure PRNG (SRNG)   

# TRNG, PRNG, and SPRNG

These terms describe different ways of generating random or pseudorandom numbers.

## 1. TRNG — True Random Number Generator

**TRNG** stands for **True Random Number Generator**.

A TRNG generates randomness from a **physical process** that is unpredictable.

Examples of physical sources:

- Electronic noise
- Thermal noise
- Radioactive decay
- Atmospheric noise
- Timing variations

### Example

A hardware device measures unpredictable electronic noise:

```
Physical Noise
      ↓
  TRNG
      ↓
Random Numbers
```


## LSFR 
## Data Encryption Standard (DES)
### Code
```python
IP = [58,50,42,34,26,18,10,2,60,52,44,36,28,20,12,4,
      62,54,46,38,30,22,14,6,64,56,48,40,32,24,16,8,
      57,49,41,33,25,17,9,1,59,51,43,35,27,19,11,3,
      61,53,45,37,29,21,13,5,63,55,47,39,31,23,15,7]

FP = [IP.index(i)+1 for i in range(1,65)]

E = [32,1,2,3,4,5,4,5,6,7,8,9,8,9,10,11,12,13,
     12,13,14,15,16,17,16,17,18,19,20,21,20,21,
     22,23,24,25,24,25,26,27,28,29,28,29,30,31,32,1]

P = [16,7,20,21,29,12,28,17,1,15,23,26,5,18,31,10,
     2,8,24,14,32,27,3,9,19,13,30,6,22,11,4,25]

PC1 = [57,49,41,33,25,17,9,1,58,50,42,34,26,18,
       10,2,59,51,43,35,27,19,11,3,60,52,44,36,
       63,55,47,39,31,23,15,7,62,54,46,38,30,22,
       14,6,61,53,45,37,29,21,13,5,28,20,12,4]

PC2 = [14,17,11,24,1,5,3,28,15,6,21,10,23,19,12,4,
       26,8,16,7,27,20,13,2,41,52,31,37,47,55,30,40,
       51,45,33,48,44,49,39,56,34,53,46,42,50,36,29,32]

S = [
    "e4d12fb83a6c5907 0f74e2d1a6cb9538 41e8d62bfc973a50 fc8249175b3ea06d",
    "f18e6b34972dc05a 3d47f28ec01a69b5 0e7ba4d158c6932f d8a13f42b67c05e9",
    "a09e63f51dc7b428 d709346a285ecbf1 d6498f30b12c5ae7 1ad069874fe3b52c",
    "7de3069a1285bc4f d8b56f03472c1ae9 a690cb7df13e5284 3f06a1d8945bc72e",
    "2c417ab6853fd0e9 eb2c47d150fa3986 421bad78f9c5630e b8c71e2d6f09a453",
    "c1af92680d34e75b af427c9561de0b38 9ef528c3704a1db6 432c95fabe17608d",
    "4b2ef08d3c975a61 d0b7491ae35c2f86 14bdc37eaf680592 6bd814a7950fe23c",
    "d2846fb1a93e50c7 1fd8a374c56b0e92 7b419ce206adf358 21e74a8dfc90356b"
]

S = [s.split() for s in S]

def perm(b, table):
    return ''.join(b[i-1] for i in table)

def xor(a, b):
    return ''.join(str(int(x)^int(y)) for x,y in zip(a,b))

def keys(key):
    k = perm(key, PC1)
    c, d = k[:28], k[28:]
    result = []

    for n in [1,1,2,2,2,2,2,2,1,2,2,2,2,2,2,1]:
        c, d = c[n:]+c[:n], d[n:]+d[:n]
        result.append(perm(c+d, PC2))

    return result

def des(block, ks):
    b = perm(block, IP)
    l, r = b[:32], b[32:]

    for k in ks:
        x = xor(perm(r, E), k)
        z = ""

        for i in range(8):
            v = x[i*6:i*6+6]
            row = int(v[0]+v[-1], 2)
            col = int(v[1:5], 2)
            z += f"{int(S[i][row][col],16):04b}"

        l, r = r, xor(l, perm(z, P))

    return perm(r+l, FP)

key = f"{int(input('Key (hex): '),16):064b}"
x = f"{int(input('Plaintext (hex): '),16):064b}"

k = keys(key)
y = des(x, k)

print("Ciphertext:", f"{int(y,2):016X}")
print("Decrypted:", f"{int(des(y,k[::-1]),2):016X}")
```

### Output
```

```
