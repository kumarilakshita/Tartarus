---
title: JPEG DCT-Based Steganography
slug: jpeg-dct-steganography
tags: [steganography, jpeg, dct, frequency-domain]
---
# jpeg dct steganography

## 1. What is it?

jpeg dct steganography hides data inside the compressed maths of a jpeg, not in its pixels. when a camera or phone saves a jpeg, the picture is chopped into tiny 8x8 blocks and each block is run through a transform called the discrete cosine transform (dct). the result is a grid of frequency coefficients: a few big ones that carry the rough shape, and many small ones that carry fine detail. hiding tools quietly flip the lowest bits of selected coefficients to spell out a secret message. the file still opens like a normal photo.

## 2. How does it work?

first, the jpeg is decoded just enough to reach the coefficient stage — before the final image is rebuilt. each 8x8 block produces 64 dct coefficients, arranged from low frequency (top-left) to high frequency (bottom-right).
```
8x8 pixel block          after DCT (coefficients)
+----------------+        +----------------+
|                |        | DC   |  low   |
|   raw pixels   |   ->   | freq |  freq  |
|                |        |------|--------|
|                |        | high | highest|
+----------------+        +----------------+
```
mid-frequency coefficients are the sweet spot: they are less visually sensitive than low frequencies, but they survive jpeg quantization better than the highest ones. tools like JSteg write message bits into the lsb of those coefficients. smarter tools like F5 shrink the coefficients slightly before embedding, which keeps the histogram looking natural and resists the classic chi-square detection attack.

## 3. How to detect it?

- run `stegdetect` on the jpeg — it flags files whose coefficient statistics look embedded.
- compare the histogram of dct coefficients: clean jpegs show a smooth falloff, embedded ones show paired-value anomalies (the chi-square attack).
- if the file is password-protected, it may be steghide — try `steghide extract -sf image.jpg` with likely passphrases.
- in Tartarus, jpeg samples embedded with steghide are recovered with the steghide tool, and the answers file records the passphrase when one is needed.

## 4. Why does it matter?

unlike appending data after eof or hiding in exif, dct stego survives re-saving only if the quality stays high — recompression tends to wash the bits out. it is a good example of hiding information in the *maths* of a file rather than in its visible structure, which is exactly the kind of thing Tartarus trains you to hunt for.

## Sources

- HackTricks — Steganography tricks: https://book.hacktricks.xyz/crypto-and-stego/stego-tricks
- Westfeld & Pfitzmann, "Attacks on Steganographic Systems" (F5 / chi-square attack)
- CTF101 steganography primer: https://ctf101.org/
