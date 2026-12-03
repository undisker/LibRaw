# Licensing and provenance of this fork

What is in this repository, where each part came from, under which licence it
may be shipped, and which questions are still open. Written for the case this
fork exists for: a commercial, closed-source application (the host application) that
ships the library as a separate shared library.

This is an engineering record, not legal advice. The points marked **[lawyer]**
are the ones worth a lawyer's hour before a release.

---

## 1. What the library is made of

| Part | Origin | Licence |
|---|---|---|
| LibRaw itself | upstream `LibRaw/LibRaw`, merged through `70513b5` (snapshot 202611) | LGPL-2.1 **or** CDDL-1.0, at the recipient's choice |
| dcraw code inside LibRaw | Dave Coffin, the non-"RESTRICTED" parts only (upstream's statement in `COPYRIGHT`) | as LibRaw |
| DCB demosaic, FBDD denoise | Jacek Gozdz | BSD 3-clause |
| X3F (Foveon) reader | Roland Karlsson | BSD-style |
| Pieces of Adobe DNG SDK 1.4 | Adobe, as upstream uses them | MIT, per upstream's `COPYRIGHT` |
| Checked arithmetic, OpenMP work, CMake build, C API additions, headerless camera entries, ARRIRAW reader, `packed_lsbfirst_load_raw` | written for this fork (see `git log upstream/master..`) | offered under LibRaw's two licences |
| Sony lossless ARW tile decoder (`sony_ljpeg_load_raw_tiles`, `internal/losslessjpeg_lut.h`) | upstream pull request #886 by its author, not merged upstream when taken | LibRaw's two licences - upstream's `CONTRIBUTING.md`: "By submitting a patch or Pull Request, you explicitly agree that your contributed code can be distributed under both" |
| JPEG XL DNG loader, `src/decoders/jxl_dng.cpp` | written for this fork; calls libjxl | LibRaw's two licences |

Linked at build time, shipped as separate shared libraries
(`cmake/build-deps.cmake` pins the versions):

| Library | Licence | Needed for |
|---|---|---|
| zlib-ng | zlib | Deflate DNG |
| libjpeg-turbo | IJG + BSD 3-clause + zlib | lossy DNG, Kodak JPEG raw |
| libjxl | BSD 3-clause (with Google's additional patent grant, `PATENTS`) | JPEG XL DNG |
| highway (inside libjxl) | Apache-2.0 or BSD 3-clause | |
| brotli (inside libjxl) | MIT | |
| Little CMS 2 (inside libjxl) | MIT | |

Not used, deliberately: the Adobe DNG SDK, the GoPro GPR SDK, RawSpeed - large
third-party codebases with their own CVE histories; for the DNG SDK also an
uncapped indemnity to Adobe on commercial distribution and a monthly stream of
security releases.

No sample images are stored in the repository. The test corpus
(raw.pixls.us) is CC0 and is downloaded when a test run needs it.

### Provenance checks that were actually run

- The headerless camera entries are measurements of the sample files (file
  size, row stride by autocorrelation, CFA phase by rendering) - facts, not
  code taken from elsewhere.

### A note on authorship

Much of the fork-only code was written with an AI coding assistant (the
`Co-Authored-By` lines in `git log` say which commits). That introduces no
third-party licence. Whether AI-assisted code is itself protected by copyright
varies by jurisdiction and is unsettled; it matters only if the fork's own code
ever had to be *enforced* against someone, not for the right to ship it.

---

## 2. Shipping LibRaw inside a commercial product

The recipient of LibRaw picks one of the two licences. Both allow this use; the
obligations differ.

**LGPL-2.1** (what `BINARIES.md` assumes):

- The library must stay replaceable by the user. Shipping it as a separate
  `raw.dll` / `libraw.dylib` / `libraw.so`, loaded at run time, is the standard
  way to meet that.
- The source of the library *as shipped* - this fork, at the tagged commit the
  binary was built from - must be available to recipients. The fork is a public
  repository, which covers it; the release must name the tag.
- Ship the LGPL text and say prominently that the product uses LibRaw.
- Section 6 requires that the product's own licence terms permit "modification
  of the work for the customer's own use and reverse engineering for debugging
  such modifications". A EULA with a blanket no-reverse-engineering clause needs
  a carve-out for this. **[lawyer]**

**CDDL-1.0** (the alternative):

- File-level copyleft: the source of the LibRaw files, modified or not, must be
  available; the executable may be distributed under different terms, and
  section 3.6 explicitly allows a "Larger Work" combining covered code with
  code under other licences.
- No relinking requirement and no reverse-engineering clause.

Either way, the attribution list of the product must name LibRaw, the parts in
the first table with their own notices (DCB/FBDD, X3F, Adobe DNG SDK pieces),
and every linked library.

---

## 3. GoPro GPR (VC-5): not in this branch

GoPro `.GPR` decoding is kept on the branch `claude/optimistic-darwin-fc9qdk`,
together with its own account of the licensing question: GoPro publishes its
decoder under Apache-2.0 or MIT, but holds patents on this kind of Bayer
compression (the last of them runs to April 2030), and whether a decoder
derived from GoPro's code is licensed for them is not settled. Nothing of it
is built from `master`; upstream's placeholder answers "unsupported format".

---

## 4. JPEG XL

libjxl is BSD 3-clause and ships a `PATENTS` file (read in the pinned tag,
v0.11.1): Google grants "a perpetual, worldwide, non-exclusive, no-charge,
royalty-free, irrevocable ... patent license" for its implementation. That the
format as a whole is royalty-free is the project's stated position and is
repeated here from general knowledge, not from a document read for this file.

---

## 5. Checklist for a release

- [ ] Built from a tagged commit of this fork; the tag is named in the product.
- [ ] Licence chosen for LibRaw (LGPL-2.1 or CDDL-1.0) and its text shipped.
- [ ] If LGPL: the EULA permits modification of the library and reverse
      engineering for debugging such modifications.
- [ ] Attribution list names: LibRaw; dcraw (Dave Coffin); DCB/FBDD (Jacek
      Gozdz); X3F tools (Roland Karlsson); Adobe DNG SDK 1.4 portions; zlib-ng;
      libjpeg-turbo (IJG notice: "this software is based in part on the work of
      the Independent JPEG Group"); libjxl, highway, brotli, Little CMS.
- [ ] No Adobe DNG SDK, GoPro GPR SDK or RawSpeed in the build
      (`libraw_capabilities()` bits 0, 1, 2, 8 are clear).
