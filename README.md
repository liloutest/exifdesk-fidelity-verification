# EXIFDesk / EXIF Studio — Lossless Photo Metadata Fidelity Verification (v1)

Reproducible, byte-level verification harness and CC0 synthetic fixtures testing whether EXIF/GPS editing and metadata removal preserve encoded image payloads and decoded raw pixels across **JPEG**, **PNG**, **WebP** (lossy, lossless, animated), and **classic TIFF 6.0** (LZW, Deflate, 16-bit, multipage) without recompression.

- **Web report & interactive hashes:** [exifdesk.com/fidelity-verification](https://exifdesk.com/fidelity-verification)
- **Step-by-step verification tutorial:** [How to verify EXIF removal without image recompression](https://exifdesk.com/blog/verify-exif-removal-without-recompression)
- **Local browser EXIF tools:** [Remove EXIF & GPS](https://exifdesk.com/remove-exif) · [EXIF Viewer](https://exifdesk.com/exif-viewer) · [TIFF Metadata Editor](https://exifdesk.com/edit-tiff-metadata) · [Batch EXIF Editor](https://exifdesk.com/batch-exif-editor)

> **Scope note:** This is a product-authored synthetic verification kit (v1, published 2026-10-30), not independent third-party certification or an exhaustive camera compatibility study. Every limitation is documented below and in [results.json](./results.json).

---

## What is tested (9 fixtures × 4 operations = 36 transformations)

| Fixture | Format & Traits | Encoded Image Payload | Decoded Raw Pixels | Operations Tested |
| --- | --- | --- | --- | --- |
| `jpeg.jpeg` | JPEG (q=80) | 4 / 4 identical | 4 / 4 identical | `edit`, `gps`, `exif`, `all` |
| `png.png` | PNG (RGBA) | 4 / 4 identical | 4 / 4 identical | `edit`, `gps`, `exif`, `all` |
| `webp-lossy.webp` | WebP (lossy) | 4 / 4 identical | 4 / 4 identical | `edit`, `gps`, `exif`, `all` |
| `webp-lossless.webp` | WebP (lossless) | 4 / 4 identical | 4 / 4 identical | `edit`, `gps`, `exif`, `all` |
| `webp-animated.webp` | WebP (animated, 2 frames) | 4 / 4 identical | 4 / 4 identical | `edit`, `gps`, `exif`, `all` |
| `tiff-lzw.tiff` | Classic TIFF 6.0 (LZW) | 4 / 4 identical | 4 / 4 identical | `edit`, `gps`, `exif`, `all` |
| `tiff-deflate.tiff` | Classic TIFF 6.0 (Deflate) | 4 / 4 identical | 4 / 4 identical | `edit`, `gps`, `exif`, `all` |
| `tiff-16bit.tiff` | Classic TIFF 6.0 (16-bit RGB) | 4 / 4 identical | 4 / 4 identical | `edit`, `gps`, `exif`, `all` |
| `tiff-multipage.tiff` | Classic TIFF 6.0 (2 pages) | 4 / 4 identical | 4 / 4 identical | `edit`, `gps`, `exif`, `all` |

Plus **`originals.zip`**: verifies all 9 source fixtures packed with ZIP `STORE` extract byte-for-byte identical to `manifest.json` SHA-256 digests.

---

## Reproduce locally

Requires **Node.js >= 22.13**. No photos are uploaded anywhere; verification reads only the local files in this repository.

```bash
git clone https://github.com/liloutest/exifdesk-fidelity-verification.git
cd exifdesk-fidelity-verification
npm install
npm run verify
```

Expected output:

```text
PASS: 36 transformations; payload and decoded pixels identical; metadata assertions pass; 9 originals use STORE with identical bytes.
Decoder versions: { sharp: '0.35.4', libvips: '8.18.6' } Published: { sharp: '0.35.4', libvips: '8.18.6' }
```

### What `verify.cjs` checks

1. **Byte-exact regeneration:** Regenerates all 36 output files from `fixtures/` using the exact extracted writers (`metadata-formats.js` and `jpeg-and-zip.js`) and verifies every output SHA-256 matches `outputs/` and `results.json`.
2. **Encoded image payload preservation:**
   - **JPEG:** compressed scan bytes from the first SOS (`0xFFDA`) marker to EOF.
   - **PNG:** image, animation, and required color chunks (`IDAT`, `IHDR`, `acTL`/`fcTL`/`fdAT`, etc.).
   - **WebP:** compressed `VP8`/`VP8L`, alpha, animation, and `ICCP` chunks.
   - **Classic TIFF 6.0:** all strip/tile image payloads across every page.
3. **Independent pixel decoding:** Decodes before/after images with `sharp` (without auto-orientation, preserving 16-bit `ushort` depth, multi-page frames, and animation frame delays) and checks raw pixel SHA-256 equality.
4. **Metadata assertions:**
   - `edit`: updates `Artist`, `Make`, and GPS coordinates to known test values.
   - `gps`: clears EXIF GPS while retaining `Artist`.
   - `exif` & `all`: clears tested descriptive metadata fields.
5. **Originals ZIP:** Confirms all 9 source files are stored with ZIP `STORE` and unchanged bytes.

---

## Documented limitations

- Synthetic 3×2 color grids are reproducible examples, not certification across arbitrary camera vendor extensions, malformed directories, or large-file stress tests.
- Classic TIFF 6.0 only; BigTIFF is intentionally not modified.
- Fixtures have no EXIF orientation rotation; removing orientation metadata on rotated photos can change visual display even when compressed image bytes stay identical.
- `gps`-only removal clears EXIF GPS fields only; location clues can still exist in XMP, IPTC, filenames, or the visible scene. Metadata removal is not a forensic anonymity guarantee.
- `originals.zip` intentionally retains original metadata along with unchanged source bytes.

---

## Licenses & attribution

- **Synthetic fixtures (`fixtures/`) and transformed outputs (`outputs/`):** dedicated under [CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/) for free reuse in tutorials and tests.
- **Verification harness and writer snapshots:** provided for verification purposes; third-party libraries in `vendor/` retain their upstream licenses (`piexifjs` MIT, `exifr` MIT, `JSZip` MIT/GPLv3, `pako` MIT, `sharp` Apache-2.0).

## Citation

> EXIF Studio / EXIFDesk. *Metadata fidelity verification, v1* (2026-10-30). https://exifdesk.com/fidelity-verification#results

Questions or bug reports: `support@exifdesk.com`
