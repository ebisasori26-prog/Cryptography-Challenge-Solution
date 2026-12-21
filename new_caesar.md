# New Caesar - CTF Challenge Solution

## Challenge Description
The challenge uses a custom Caesar cipher combined with Base16 encoding.

## Analysis
From the provided Python script:
- The custom alphabet is `abcdefghijklmnop`.
- The encryption uses a single-character key.
- Each plaintext character is converted into two characters using B16 encoding.

## Solution
I tested all possible keys from `a` to `p` and found the correct key.

**Recovered key:** `g`

I reversed the Caesar shift and decoded the B16 data into ASCII characters.

## Decrypted Output

```text
et_tu?_a2da1e18af49f649806988786deb2a6c
```

## Conclusion
The challenge was solved by understanding the encryption algorithm and reversing its two encoding steps.
