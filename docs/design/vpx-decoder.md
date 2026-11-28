# In-house VP8 and VP9 decoding: design

Status: proposal, 2026-11-28. Nothing here is implemented yet.

This document decides how VP8 and VP9 decoding moves out of the third-party
module `github.com/thesyncim/govpx` (v0.5.2, BSD-3-Clause, "Copyright (c) 2026,
The govpx authors") and into go-avkit modules built on `go-videodsp/kernels`.
It covers five things: the strategy (port or rewrite), the module layout, the
kernels, the migration of `go-avkit/decode`, and the milestones.

Each statement is marked as one of three kinds:

- **measured**: the number comes from a run that is cited.
- **read**: taken from a file or section that was opened, cited by path and
  line, or by section and page.
- **inferred**: not checked yet. Each inferred statement names the step that
  will check it.

## 0. Starting point

### Who calls govpx today

`go-avkit/decode` is at v0.19.1, `e59325a`. Its `vpx.go` holds
`type vpx struct{vp8 *govpx.VP8Decoder; vp9 *govpx.VP9Decoder; free []planeSet}` (read).

- **Threads.** `vp9Options` turns on `Threads` and `DecoderRowMT` when
  `Config.Threads >= 2`. `vp8Options` caps VP8 at 2 threads, which is a
  two-stage row pipeline.
- **Recycle.** This is not a decoder feature. It is a pool of at most
  `maxFreePlanes = 4` packed output plane sets. `vpxFrame` copies govpx's
  strided `Image` into those packed planes with `packPlane8/16`.
- **Errors.** `classifyVPX` maps govpx's sentinels onto decode's: unsupported,
  over-limit, closed, and bitstream errors.
- **Duplicated parsing.** `checkVPX`, `vp9Frames`, `vp9FrameSize` and a private
  `bitReader` repeat the superframe split and header parse that `go-avkit/vp9`
  already provides (`SplitSuperframe`, `ParseHeader`).
- **Tests that use govpx types.** `vpx_guard_test.go` and `vpx_threads_test.go`
  use govpx types and seams (`newGovpx8`, `newGovpx9`).

### Conformance (measured)

The decode README reports 373 of 376 libvpx test vectors matching libvpx's md5
on every picture, with and without `GOEXPERIMENT=simd`. The three VP9 4:4:0
vectors are refused with `ErrUnsupported`, and 0 vectors differ.

The tests are `vpx_libvpx_test.go:23` (`const libvpxVectors = 376`) and
`TestLibvpxVectorsThreaded`. The vectors are fetched by `tools/vpxfetch`.

### Speed (measured)

The source is go-avkit/decode#125, comment "Measured on tag v0.19.0". Setup:

- 1080p crowd_run, first 300 frames, encoded by libvpx at 4 Mb/s.
- Linux/amd64, Ryzen 9 7950X, one pinned core, 5 interleaved rounds.
- 1-minute load between 1.0 and 3.4.
- Reference: libvpx through `ffmpeg -threads 1`.

Single-thread µs per frame:

| stream     | decode t1 | t1+Recycle | libvpx x1 | ratio (t1) |
|------------|-----------|------------|-----------|------------|
| VP9 1-tile | 7495      | 7260       | 2623      | 2.86x      |
| VP9 4-tile | 7553      | 7319       | 2610      | 2.89x      |
| VP8        | 5172      | 4927       | 2427      | 2.13x      |

Where the time goes (measured, profiles from #125 and the 2026-11-28 handoff):

- **VP9:** vertical convolve about 20%, loop filter 23%.
- **VP8:** loop filter 30% in #125 and 40% in the handoff; token reading 20%;
  `runtime.memmove` 12.5%, which is decode's per-frame copy.

### The existing go-avkit pieces (read)

- **go-avkit/vp8** has `ParseFrameTag`, `ParseKeyFrameHeader` (it stops before
  the token probabilities), segmentation, loop-filter and quantiser headers.
- **go-avkit/vp9** has `ParseHeader` (uncompressed header up to the render
  size) and `SplitSuperframe`. Its README says "It does not decode frames".
- **go-avkit/boolcoder** has a bool decoder with a 32-bit window. It refills
  one byte per `fill()` and normalises one bit per loop turn, and `Literal`
  loops `Bool(128)`. That is correct but too slow for a decoder's token loop.

### govpx's size (measured at v0.5.2)

Source lines, excluding tests. Counted with `git ls-files` and `git show` per
file. The total is 230,794 source and 260,662 test lines, and the encoder
accounts for most of it.

| part | source lines |
|---|---|
| VP9 decoder: `internal/vp9/decoder` | 7,515 |
| VP9 decoder: `internal/vp9/codec/vp9_decoder*.go` (8 files: core, adapt, highbd, loopfilter, mfqe, modes, rowmt_modes, threading) | 10,848 |
| VP9 decoder: `dsp` (part of it is encoder SAD and variance) | 9,970 |
| VP9 decoder: `tables` | 3,332 |
| VP9 decoder: `common` | 1,213 |
| VP9 decoder: `bitstream` | 1,026 |
| VP8 decoder: `internal/vp8/decoder` | 6,182 |
| VP8 decoder: `dsp` | 3,727 |
| VP8 decoder: `boolcoder` | 1,366 |
| VP8 decoder: `common` | 949 |
| VP8 decoder: `tables` | 824 |
| VP8 decoder: its share of `internal/vp8/codec` (40,535 lines, encoder and decoder mixed) | not yet separated |
| `internal/pixel`, Go-SIMD dataflow used by both decoders | 14,296 |

Licences on `internal/pixel` (read): it is copied from `thesyncim/goav1`
(BSD-2-Clause), with that project's notice and patent text kept under
`third_party/goav1/`.

govpx contains no `.s` files. All of its SIMD is Go SIMD and needs
`GOEXPERIMENT=simd`. govpx is pinned to libvpx v1.16.0
(`1024874c5919305883187e2953de8fcb4c3d7fa6`, from `UPSTREAM.md`). Its NOTICE
requires ported code to cite the libvpx source files.

## 1. Decision: port the decoder subset of govpx; libvpx stays the oracle

**Decision.** We port the decoder subset of govpx v0.5.2 into go-avkit and
keep its notices. Then we replace its DSP one kernel family at a time with
`go-videodsp/kernels`. We do not rewrite either decoder from the specifications.

Why porting reaches 373/0 sooner:

1. **A port reaches parity on day one.** The ported code is the code that
   produces 373/0 today. The only work at that step is mechanical: cut out the
   encoder, rename packages, and keep the notices. The check is the existing
   vector suite plus a govpx-versus-port differential run (§4, step D0).
2. **A rewrite must earn every vector again.** govpx itself shows how much that
   costs.
   - It needed upstream fixes to make 32 more VP9 vectors match, and profiles 1
     to 3 started decoding at the same time: go-avkit/decode#128, govpx v0.3.1.
   - The VP9 specification v0.7 is 167 pages of normative process, and every
     page of it is exercised by the 376 vectors: reference scaling (§5.16),
     intra-only frames, odd sizes, high bit depth (§5.20), and the
     probability-adaptation rules (§8.4). Source: the contents pages, which were
     opened.
   - A rewrite delays the first in-house release by the whole of that work. A
     port delays nothing.
3. **Speed comes from the kernels, not from the bitstream code.** About 43%
   (VP9) to 60%+ (VP8) of the measured time is spent in convolution, the loop
   filter and token reading. Those are exactly the parts that §3 replaces with
   new code, whichever strategy is chosen. Rewriting the parsing and control
   code would buy correctness risk and no speed.
4. **Licences.** go-avkit modules are BSD-3-Clause (`go-avkit/vp9/LICENSE`,
   read) and govpx is BSD-3-Clause, so they are compatible.
   - The port keeps the govpx copyright notice on every derived file and adds
     the following under `third_party/`: govpx's LICENSE and NOTICE, goav1's
     BSD-2 notice and patent text (only while code from `internal/pixel`
     remains), and libvpx's `LICENSE` and `PATENTS`.
   - These notices are never removed from a file that still derives from govpx.

**What a rewrite would have bought, and how the port still gets it.**

- *Code we understand.* Each replaced kernel family is written from the libvpx
  C and the specification. The bitstream code that remains is reviewed as it
  moves.
- *No Go-SIMD dependency.* Steps K1 to K4 make the hot paths assembly
  (NEON/AVX2) through go-asmgen. After that, speed no longer depends on
  `GOEXPERIMENT=simd` (inferred; measured at each step).

**The oracle.** libvpx is the oracle, through the md5 of every picture in the
376 vectors. The kernels have an additional oracle: a portable Go reference that
is a line-by-line port of the libvpx C function it replaces, cited by path.

Bit identity is the contract here, not merely a porting step. VP8 and VP9
decoding are normative:

- VP9 v0.7 §8 defines the output samples exactly.
- RFC 6386 ships a reference decoder as Attachment One (§20).

So a kernel that is "within a bound" is a wrong decoder. Section 3 shows that
inverse-transform intermediates are int16 for valid 8-bit streams. That fact is
what makes exact SIMD cheap.

## 2. Module layout; where Threads and Recycle live

```
go-avkit/boolcoder   + Reader: wide-window bool decoder (VP8 and VP9 share the arithmetic)
go-avkit/vp8         vp8 (headers, existing) + vp8/decoder (new, public)
go-avkit/vp9         vp9 (headers, superframes, existing) + vp9/decoder (new, public)
go-avkit/vpx         NEW, shared decoder plumbing for both codecs:
                       vpx/frame   bordered frame buffers, reference pool, Image views
                       vpx/rowmt   row and tile worker synchronisation
                       vpx/pixel   TRANSITIONAL: ported govpx internal/pixel subset; deleted at K5
go-videodsp/kernels  + vpx (shared VP8/VP9 kernels), vp8, vp9 packages (§3)
go-avkit/decode      unchanged API; imports vp8/decoder and vp9/decoder; Recycle stays here
```

**Why `go-avkit/vpx` exists.** Both decoders import govpx's `internal/pixel`.
This was read with `git grep "govpx/internal/pixel"` over
`internal/vp8/{decoder,dsp}`, `internal/vp9/dsp` and
`internal/vp9/codec/vp9_decoder*.go`.

- A Go `internal` package cannot be imported from another module.
- The fleet rule is one implementation in the lowest shared library.
- So the shared, non-kernel plumbing gets a single home.

`vpx/pixel` is explicitly temporary. Each kernel step deletes what it replaces,
and K5 deletes the package. `frame` and `rowmt` stay, because they are decoder
infrastructure and not DSP.

**Why the decoders live in the existing modules.** `vp8.ParseKeyFrameHeader`
and `vp9.ParseHeader` already exist, and the new decoders become their callers.
Decode can then stop duplicating the superframe and header parse (`checkVPX`,
`vp9Frames`, `bitReader`).

**Decoder API: govpx-shaped, so that D0 is only an import swap.**

- Construction: `decoder.New(decoder.Options{Threads int, RowMT bool, ...})`.
- Calls: `Decode(packet []byte) error`, a frame accessor that returns a strided
  `Image`, and `Close()`.
- The `Image` aliases decoder storage and stays valid until the next `Decode`.
- The error sentinels keep their meaning: not implemented, frame rejected,
  closed, invalid data, need key frame. That way `classifyVPX` changes only its
  import.

**Threads** becomes a field of `decoder.Options` in each codec. Both codecs use
`vpx/rowmt`.

- **VP9:** tile-parallel plus row-MT, with the same semantics as govpx's
  `Threads` + `DecoderRowMT`.
- **VP8:** starts at govpx's 2-stage pipeline. Milestone T1 widens it to N
  workers over macroblock rows (inferred from libvpx having VP8 MB-row
  threading; `vp8/decoder/threading.c` is to be opened at T1).

The note in decode's `Config.Threads` doc that VP9 above 8 bits is serial
remains true until T1 measures otherwise.

**Recycle stays in decode.** It pools decode's packed output planes, not decoder
buffers, so moving it would change decode's API for nothing. The decoder can
make it cheaper:

- `vpx/frame` keeps a reference-frame pool, so the decoder stops allocating per
  frame.
- Milestone F1 adds `DecodeInto`, an optional path in which the decoder writes
  the final picture straight into caller-owned packed planes. That removes the
  per-frame copy, which was 12.5% of VP8 time (#125).

## 3. Kernels for go-videodsp/kernels

### Rounding: VP8 and VP9 versus HEVC (read)

**VP9 inter prediction**, VP9 v0.7 §8.5.2, p. 87 (opened):

```
intermediate[r][c] = Clip1(Round2(s, 7))      // horizontal pass
pred[r][c]         = Clip1(Round2(s, 7))      // vertical pass over intermediate
intermediateHeight = (((h - 1) * yStep + 15) >> 4) + 8
```

- There are 8-tap `subpel_filters[4][16][8]`, each summing to 128: regular,
  smooth, sharp, bilinear.
- The libvpx counterpart is `vpx_dsp/vpx_convolve.c:22-107`
  (`clip_pixel(ROUND_POWER_OF_TWO(sum, FILTER_BITS))`, with `FILTER_BITS = 7`)
  and `:158-190` (`temp[64 * 135]`, horizontal then vertical).
- Averaging is `ROUND_POWER_OF_TWO(dst + res, 1)` (`:192-204`).
- The tables are in `vp9/common/vp9_filter.c:15-79`.

**VP8 inter prediction**, RFC 6386 §18.3 (opened): `return clamp255((a + 64) >> 7);`
after each pass, with 6 taps summing to 128, horizontal into `temp[9][4]`, then
vertical.

- libvpx: `vp8/common/filter.c:15-31` holds the tables (`vp8_sub_pel_filters[8][6]`
  and `vp8_bilinear_filters[8][2]`), and `:33-109` holds the two passes.
- `VP8_FILTER_SHIFT = 7` (`filter.h:22`).

**HEVC**, by contrast (`go-videodsp/kernels` `hevc.HPass8`, `VPass8`):

- 6-bit filters.
- An unclipped 14-bit `int16` intermediate.
- Rounding deferred to the weighting stage.

So the HEVC pass arithmetic is **not reusable**. Neither is H.264's fixed
`1,-5,20,20,-5,1` filter with its `+16 >> 5` rounding (`mc.PutLuma`).

What generalises is one go-asmgen builder: "N-tap multiply-accumulate with a
per-call coefficient vector, `round-shift R`, and saturate to u8 between
passes", parameterised by N = 6 or 8, R = 7, and the clip policy. It covers:

- VP8 (6, 7, clip);
- VP9 (8, 7, clip);
- H.264's full-sample passes (6, 5, fixed taps).

### Inverse transform

- **VP9 v0.7 §8.7.2, p. 100 (opened).** The final rounding is
  `Round2(T[i], Min(6, n + 2))`, that is 4, 5, 6 and 6 for 4x4 to 32x32.
- **libvpx (read).** `vpx_dsp/inv_txfm.c` has the shifts at `:173`, `:345`,
  `:742` and `:1206`. The constants are 14-bit cospi (`DCT_CONST_BITS 14`,
  `txfm_common.h:17`; `cospi_16_64 = 11585`).
- **HEVC.** The `hevc.IDCT` matrix is 7-bit (64/83/36), so it is **not reusable**.
- **SIMD lanes.** `vpx_dsp/inv_txfm.h:24-59` says intermediates stay within
  int16 for valid 8-bit streams, 18 bits at 10-bit and 20 bits at 12-bit.
  `WRAPLOW` only wraps under `CONFIG_EMULATE_HARDWARE` (`:62-91`).
  - 8-bit kernels may use 16-bit lanes.
  - High-bit-depth kernels use 32-bit lanes.
  - An invalid stream may produce different (but memory-safe) output, exactly
    as in libvpx.
- **VP8.** `vp8/common/idctllm.c` has `20091` and `35468` at `:26-27`, the IDCT
  at `:29` and the inverse WHT at `:127`.

### Loop filter (read)

**One shared kernel.** `vp8/common/loopfilter_filters.c:45-88` (`vp8_filter`)
is arithmetically the same as VP9's `filter4` (`vpx_dsp/loopfilter.c:80-110`).
That includes the mask: `mask - 1` on a boolean equals `~mask`. One `Filter4`
kernel therefore serves VP8's normal inner-edge filter and VP9's 4-wide filter.

The rest is codec-specific:

- **VP9 only:** `filter8` (`:162-176`) and `filter16` (`:235-282`), the flat
  masks (`:48`, `:61`), the `_dual` entry points (`:112-354`), and the
  high-bit-depth versions (`:429+`).
- **VP8 only:**
  - The macroblock-edge filter (`:138`). Its taps are 27, 18 and 9, as in
    `(27*w + 63) >> 7`, RFC 6386 §15.3 (opened).
  - The simple filter (`:238-300`).

The H.264 `lf.Deblock*` kernels share the edge gather/transpose builders but not
the arithmetic.

### What goes where

| package | kernels | 8-bit first; then |
|---|---|---|
| `kernels/vpx` | `Filter4` H/V (+dual); convolve copy/avg (or reuse `pix` if it already has a `(a+b+1)>>1` average; inferred, checked at K2) | — |
| `kernels/vp9` | `Convolve8{H,V,HV}` put/avg, w ∈ {4,8,16,32,64}, kernel table index; scaled `Convolve8` (x/y step); `LPF{H,V}{8,16}[Dual]`; `IDCT{4,8,16,32}Add` with eob-specialised partial variants (`_1`, `_12`, `_10`, `_38`, `_34`, `_135`), `IADST{4,8,16}` hybrids, `IWHT4x4Add`; intra predictors `dc/v/h/tm/d45/d63/d117/d135/d153/d207` for 4 to 32 | `[]uint16` + `bd` variants for profiles 2/3 |
| `kernels/vp8` | `SixTap{16x16,8x8,8x4,4x4}`, `Bilinear*`; `MBFilter{H,V}`, `SimpleFilter{H,V}`; `IDCT4x4Add`, DC-only add, `IWalsh4x4`; intra `16x16/8x8 dc/v/h/tm`, the 10 `B_*` 4x4 modes | — |

**Reused from kernels as they are:**

- the `cpu` dispatch;
- the bounds-proved-once and `Try*` convention;
- zero allocations;
- NEON first, AVX2 second;
- a portable reference as oracle;
- the go-asmgen builders.

**NEON instructions the VPx kernels need.** Several are in design.md §1's
gap list of instructions missing from `cmd/asm`, and they go through the
go-asmgen gap registry: `SQRDMULH` (itx), `URSHR`/`RSHRN`/`SQRSHRUN`
(convolve round-shift-narrow), `UABD` (loop-filter masks), and `UADDL`/`USUBL`.
Saturating int8 `SQADD`/`SQSUB` (filter4's `signed_char_clamp`) are inferred to
be needed and are checked against the registry at K1.

**The bool decoder is not a kernel.** It goes to `go-avkit/boolcoder` as a
`Reader` with a machine-word window and normalisation by count-leading-zeros:

- The VP8 arithmetic is read from RFC 6386 §7.3:
  `split = 1 + (((range - 1) * prob) >> 8)`.
- The VP9 process is VP9 v0.7 §9.2.
- `vpx_dsp/bitreader.h` is to be opened at B1. That B1 work is what shows
  whether the VP8 and VP9 forms are identical (inferred).

## 4. Migration plan for go-avkit/decode

Every step below is a release of the module it touches, followed by a decode
release.

**Gates on every decode release:**

- `TestLibvpxVectors` and `TestLibvpxVectorsThreaded` at **373 match / 3 refused
  (4:4:0) / 0 differ**, run plain and with `GOEXPERIMENT=simd`, on amd64 and
  arm64.
- The fuzz targets, with their corpus committed.
- `govulncheck`.
- decode's exported API unchanged, checked with `gorelease` or `apidiff`
  against the previous tag.

| step | what changes | release |
|---|---|---|
| D0a | Port the govpx decoder subset into `vp9/decoder`, `vp8/decoder` and `go-avkit/vpx` (notices kept, encoder code cut). Each module runs the libvpx vectors itself (decode's `vpxfetch` list and md5s, reused). | vp8, vp9, vpx minor |
| D0b | decode gains a test-only differential lane: govpx and the port on all 376 vectors and on the fuzz corpus. Same pictures, same error class, frame by frame. | decode patch |
| D0c | decode switches `vpx.go` to the port. `classifyVPX` changes imports. `vpx_guard_test.go` and `vpx_threads_test.go` are rewritten on the new types. govpx stays only in the D0b test lane. | decode minor (dependency change) |
| D1 | `checkVPX`, `vp9Frames` and `bitReader` are replaced by `vp9.SplitSuperframe` and `vp9.ParseHeader`. Risk: `SplitSuperframe` refuses zero-size frames; whether libvpx accepts them is checked on the vectors and the corpus before switching (inferred risk). | decode patch |
| K1…K5, B1, F1, T1 | Kernel and plumbing milestones (§5). Each one lands in kernels, boolcoder, vpx, vp8 or vp9, and decode bumps the dependency. | decode patch each |
| D2 | The D0b lane is removed and govpx leaves decode's `go.mod` entirely. README, the org landing page and the docs site say "VP8/VP9 decoded by go-avkit/vp8 and go-avkit/vp9". `Config.Threads` and the package doc are updated, and the "profile 0" versus "profiles 0 to 3" inconsistency between the package doc and `NewVP9` is fixed. | decode minor |

D2 can come right after D0c. Keeping the differential lane through K1 to K5
costs one test dependency and catches any kernel that drifts from govpx's
output, so the plan keeps it until K5.

## 5. Milestones

All exit criteria use the #125 protocol:

- crowd_run 1080p, 300 frames, single thread;
- one pinned core, interleaved rounds;
- measured only when the 1-minute load is under 8;
- reference libvpx `ffmpeg -threads 1`, measured in the same session;
- numbers in µs per frame.

Each milestone also requires 373/0. The targets are **inferred**: they are the
measured share of each stage, divided by an expected kernel speed-up. Each
milestone's PR replaces its target with the measured number.

| # | milestone | exit criterion (VP9 1-tile / VP8, libvpx 2623 / 2427) |
|---|---|---|
| M0 = D0c | Port in place, decode switched | VP9 ≤ 7645, VP8 ≤ 5275 (no worse than govpx +2%) |
| B1 | Wide-window bool `Reader` in boolcoder, used by both decoders' token loops | VP8 ≤ 4700 (token reading 20% → ~10%); VP9 ≤ 7100 |
| K1 | `vpx.Filter4`, `vp9.LPF{8,16}[Dual]`, VP8 MB and simple filters: NEON + AVX2 | VP9 ≤ 6400 (loop filter 23% at 2.5x); VP8 ≤ 3500 (loop filter ~40% at 2.5x) |
| K2 | `vp9.Convolve8*` put/avg, `vp8.SixTap*` and `Bilinear*` | VP9 ≤ 5000; VP8 ≤ 3200 |
| K3 | itx (VP9 idct/iadst/wht with eob variants; VP8 idct/walsh) | VP9 ≤ 4300; VP8 ≤ 3000 |
| K4 | intra predictors and reconstruction add | VP9 ≤ 3800; VP8 ≤ 2850 |
| F1 | `vpx/frame` pool + `DecodeInto` (no per-frame copy, no per-frame allocation) | VP9 ≤ 3300; VP8 ≤ 2650; decode B/op per 300 frames ≤ 20 MB without Recycle |
| K5 | High-bit-depth kernels; `vpx/pixel` deleted; no hot path depends on `GOEXPERIMENT=simd` | profile 2 10-bit vectors ≤ 1.3x libvpx; speed without simd within 3% of speed with it |
| T1 | `vpx/rowmt`: VP8 N-worker MB-row threading; VP9 high-bit-depth row-MT | VP8 t4 ≤ 1.0x libvpx x1 (2427); VP9 1-tile t4 ≤ 2000 |
| M∞ | Parity with libvpx, single core | VP9 ≤ 2623, VP8 ≤ 2427: closes go-avkit/decode#125 |

**Order.** B1 and K1 come first because they target the largest measured shares
for VP8, which has the larger loop-filter share. K2 is next because of VP9's
20% in vertical convolution. F1 comes after the kernels, so that its gain is not
mixed in with theirs.

A milestone that misses its target is still released if it is faster than the
previous step. Its PR records the measured gap, and the gap stays an open defect
on #125.

## 6. Bibliography (opened for this document)

- *VP9 Bitstream & Decoding Process Specification*, v0.7, 22 February 2017
  (Grange, de Rivaz, Hunt). Opened: the contents, §8.5.2 p. 87–88 (inter
  prediction, `subpel_filters`), and §8.7.2 p. 100 (2D inverse transform).
- RFC 6386, *VP8 Data Format and Decoding Guide*. Opened: the contents, §7.3
  (`split`), §15.3 (MB filter), §18.3 (`interp`, `clamp255((a + 64) >> 7)`).
- libvpx `351a0abb3b9601002a6cd9a22fdae8889c0131dc` (2026-11-25). Opened:
  - `vpx_dsp/vpx_convolve.c`, `vpx_dsp/loopfilter.c`, `vpx_dsp/inv_txfm.c`,
    `vpx_dsp/inv_txfm.h`, `vpx_dsp/txfm_common.h`;
  - `vp9/common/vp9_filter.c`;
  - `vp8/common/filter.c`, `filter.h`, `loopfilter_filters.c`, `idctllm.c`.
- govpx v0.5.2 (`thesyncim/govpx`): `LICENSE`, `NOTICE`, `UPSTREAM.md`,
  `third_party/goav1/`, plus line counts and the `internal/pixel` import graph.
- go-avkit/decode v0.19.1 (`vpx.go`, `decode.go`, `README.md`) and issue #125.
- go-videodsp/kernels `docs/design/design.md` and its exported API.

**Not opened, and to open at the milestone named:**

- `vpx_dsp/bitreader.h` and `vp8/decoder/dboolhuff.h` (B1);
- `vp9/decoder/vp9_decodeframe.c` and `vp8/decoder/threading.c` (T1);
- `vp9/common/vp9_reconintra.c` and `vpx_dsp/intrapred.c` (K4).
