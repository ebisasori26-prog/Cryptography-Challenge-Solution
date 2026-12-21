# ROT13 - Challenge Solution

## Challenge Description

In this challenge, I was given an encrypted message and needed to find out which encryption technique was used to recover the original text.

## Ciphertext

`TrrmPGS{L0h_4er_Pelcg0_J4fgre}`

## Analysis

After looking at the encrypted text, I identified that it uses ROT13. ROT13 is a simple substitution cipher that replaces each letter with the letter 13 positions ahead of it in the alphabet.

## Solution

To solve the challenge, I opened CyberChef, pasted the given ciphertext into the input box, and selected the ROT13 operation. CyberChef automatically converted the encrypted text into readable characters.

## Decrypted Output

`GeezCTF{Y0h_4re_Crypt0_W4ster}`

## Conclusion

I successfully recovered the original message using ROT13 in CyberChef. This challenge helped me understand how ROT13 works and how simple substitution ciphers can be reversed easily.
