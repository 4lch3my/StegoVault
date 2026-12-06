# StegoVault

A zero-dependency, single-file client-side image steganography tool for concealing and extracting UTF-8 text inside lossless PNG images.

**Live Demo:** [https://peter-stewart.com/projects/StegoVault.html](https://peter-stewart.com/projects/StegoVault.html)

## Features

- **100% Browser-Local:** All pixel manipulation and cryptography run client-side via HTML5 `<canvas>` and the Web Crypto API—no backend, no uploads, no build step.
- **Single-File Architecture:** Entire application (HTML, CSS, steganography engine, UI logic, and canvas background) lives in [`index.html`](index.html).
- **Lossless Output:** Accepts PNG, JPEG, WebP, BMP, or GIF carriers and exports a lossless PNG containing the embedded payload.
- **Optional Encryption:** Passphrase-protected payloads are encrypted client-side with AES-256-GCM before embedding.
- **Ergonomic Input:** Supports drag-and-drop, file picker, and `Ctrl+V` clipboard image paste, plus a real-time UTF-8 capacity meter.

## Technical Overview

### Pixel Embedding & Alpha Safety

- Payload bits are packed **MSB-first** into the least-significant bit (`& 0xFE | bit`) of the **R, G, and B** channels (`3 bits/pixel`) in scanline order.
- Pixels with `alpha !== 255` are skipped during both encoding and decoding so browser `<canvas>` premultiplied-alpha rounding never corrupts embedded bits.
- Maximum usable payload capacity:

  ```text
  maxMessageBytes = floor((opaquePixels * 3) / 8) - 14 - encryptionOverhead
  ```

  where `encryptionOverhead` is `0` bytes for plain UTF-8 or `44` bytes when encrypted.

### Packet Format (`STGV` v1)

Every embedded payload is prefixed with a 14-byte big-endian header:

| Offset | Size | Field | Description |
| :--- | :--- | :--- | :--- |
| `0x00` | 4 B | Magic | `"STGV"` (`0x53 0x54 0x47 0x56`) |
| `0x04` | 1 B | Version | Protocol version (`0x01`) |
| `0x05` | 1 B | Flags | `0x00` = plain UTF-8, `0x01` = AES-256-GCM encrypted |
| `0x06` | 4 B | Length | Unsigned 32-bit big-endian payload length (bytes) |
| `0x0A` | 4 B | CRC-32 | IEEE 802.3 CRC-32 (`0xEDB88320`) computed over payload bytes |
| `0x0E` | *N* B | Payload | Raw UTF-8 bytes or `[16B salt][12B IV][ciphertext + 16B GCM tag]` |

### Optional Encryption

When a passphrase is provided, plaintext UTF-8 bytes are encrypted before LSB embedding using the Web Crypto API:

- **KDF:** PBKDF2-HMAC-SHA256 (`100,000` iterations, `16`-byte CSPRNG salt)
- **Cipher:** AES-256-GCM (`12`-byte CSPRNG IV, `16`-byte authentication tag)

## Usage & Hosting

Open [`index.html`](index.html) directly in a browser or host it on any static site provider (GitHub Pages, Cloudflare Pages, Netlify, etc.).

> **Notes:**
> - Serve over **HTTPS** (or `localhost` / `127.0.0.1`) for `crypto.subtle` AES-256-GCM encryption to be available.
> - Always share the exported PNG uncompressed—re-encoding to JPEG or sending via platforms that strip/recompress images will destroy LSB data.
