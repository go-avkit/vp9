# In-house VP8 and VP9 decoding: design

Status: proposal, revision 2, 2026-11-28. Nothing here is implemented yet.

This document decides how VP8 and VP9 decoding moves out of the third-party
module `github.com/thesyncim/govpx` and into one go-avkit module built on
`go-videodsp/kernels`. That module is `go-avkit/vpx`, described in §2.

- The source of the port is govpx **v0.5.3**. Its licence is BSD-3-Clause,
  "Copyright (c) 2026, The govpx authors".
- The consumer is `go-avkit/decode` **v0.19.1**, `vpx.go` at `e59325a`.

Each statement is marked as one of three kinds:

- **measured**: the number comes from a run that is cited.
- **read**: taken from a file or section that was opened, cited by path and
  line, or by section and page.
- **inferred**: not checked yet. Each inferred statement names the step that
  will check it.

When `go-avkit/vpx` is created, this document moves there.
`go-avkit/vp9` keeps its header-only scope.

## 0. Starting point

### What decode uses from govpx

Read in `vpx.go` at `e59325a`:

- **Construction.**
  - `govpx.VP9DecoderOptions{MaxWidth: side, MaxHeight: side}` at `:127`.
  - `govpx.DecoderOptions{MaxWidth: side, MaxHeight: side}` at `:137`.
  - Threads: VP9 gets `Threads` plus `DecoderRowMT` when `Config.Threads >= 2`;
    VP8 is capped at `Threads = 2`.
- **Per packet** (`:166-173`): `DecodeWithPTS(data, uint64(pts))`, then
  `NextFrame()` (returns an image and ok), then `LastFrameCorrupted()`. The
  corruption flag becomes `Frame.Corrupt`.
- **Images.** The image is strided and aliases decoder storage. `vpxFrame`
  copies it into packed, owned `Frame` planes (`packPlane8/16`).
- **Recycle** is decode's pool of at most `maxFreePlanes = 4` packed plane sets.
- **Errors.** `classifyVPX` maps govpx's sentinels onto unsupported, over-limit,
  closed and bitstream errors.
- **Superframes.** `vp9Frames` (`:325-337`) splits a superframe by its index.
  "A packet without a well-formed index is one frame, as govpx reads it"
  (`:325-326`), returning `[][]byte{data}` at `:331`, `:336` and `:347`.
- **Tests on govpx types.** `vpx_guard_test.go` and `vpx_threads_test.go`.
- **The govpx version** in decode's `go.mod` at `e59325a` is still **v0.5.2**
  (`go.mod:15`). Step D-1 (§4) bumps it to v0.5.3 so that the port and the
  dependency are the same code.

### Conformance (measured)

The decode README reports 373 of 376 libvpx test vectors matching libvpx's md5
on every picture, with and without `GOEXPERIMENT=simd`. The three VP9 4:4:0
vectors are refused with `ErrUnsupported`, and 0 vectors differ.

The tests are `vpx_libvpx_test.go:23` (`const libvpxVectors = 376`) and
`TestLibvpxVectorsThreaded`.

### Speed (measured)

The source is go-avkit/decode#125, comment "Measured on tag v0.19.0". Setup:

- 1080p crowd_run, first 300 frames, encoded by libvpx at 4 Mb/s.
- Ryzen 9 7950X, one pinned core, 5 interleaved rounds.
- 1-minute load between 1.0 and 3.4.
- Reference: libvpx via `ffmpeg -threads 1`.

µs per frame:

| stream     | t1   | t1+Recycle | t4   | t4+Recycle | libvpx x1 |
|------------|------|------------|------|------------|-----------|
| VP9 1-tile | 7495 | 7260       | 3448 | 3163       | 2623      |
| VP9 4-tile | 7553 | 7319       | 2745 | 2491       | 2610      |
| VP8        | 5172 | 4927       | 3601 | 3392       | 2427      |

### Profiles: partial, and they set no targets

- **VP9 1080p:** vertical convolve about 20%, loop filter 23%
  (the 2026-11-28 handoff).
- **VP8 1080p** (#125): loop filter 30%, token reading 20%,
  `runtime.memmove` 12.5%. The memmove is decode's per-frame copy.

These shares come from different builds and do not add up to a whole profile.
They give a floor, not a plan.

- Even if VP9 convolution and loop filtering cost nothing, the rest would still
  take 0.57 × 7495 ≈ **4272 µs**. That is 1.63x libvpx.
- So the rest of the VP9 decoder (parsing, mode decoding, tokens,
  reconstruction, and whatever the partial profile does not name) must get
  faster too.

For that reason milestone M0 starts with a **complete flat profile**:

- every function above 0.5%, for govpx-port and for libvpx (`perf` on
  `ffmpeg -threads 1`);
- grouped into the same stages: bool/tokens, modes/MV, inter prediction,
  intra, itx, reconstruction add, loop filter, copy/alloc, other.

Every target after M0 is derived from that table (§5).

### govpx v0.5.3 (measured and read)

Source lines, excluding tests, counted with `git ls-files` and `git show`. The
total is 231,222 source and 263,271 test lines, and the encoder accounts for
most of it.

| part | source lines |
|---|---|
| VP9 decoder: `internal/vp9/decoder` | 7,515 |
| VP9 decoder: `internal/vp9/codec/vp9_decoder*.go` (8 files) | 10,890 |
| VP9 decoder: `dsp` (part of it is encoder SAD and variance) | 9,970 |
| VP9 decoder: `tables` | 3,332 |
| VP9 decoder: `common` | 1,213 |
| VP9 decoder: `bitstream` | 1,026 |
| VP8 decoder: `internal/vp8/decoder` | 6,211 |
| VP8 decoder: `dsp` | 3,727 |
| VP8 decoder: `boolcoder` | 1,366 |
| VP8 decoder: `common` | 949 |
| VP8 decoder: `tables` | 824 |
| VP8 decoder: its share of `internal/vp8/codec` (40,579 lines, mixed) | not yet separated |
| `internal/pixel`, used by both decoders | 14,296 |

`internal/pixel` is imported by both decoders. This was read with
`git grep "govpx/internal/pixel"` over `internal/vp8/{decoder,dsp}`,
`internal/vp9/dsp` and `vp9_decoder*.go`.

`internal/pixel` derives from `thesyncim/goav1` (BSD-2-Clause). That project's
`LICENSE`, `NOTICE` and `PATENTS` sit in `third_party/goav1/`.

At govpx's root are `LICENSE`, `NOTICE`, `LICENSE.libvpx` and `PATENTS.libvpx`
(read: directory listing). govpx contains no `.s` files; its SIMD is Go SIMD
under `GOEXPERIMENT=simd`.

govpx is pinned to libvpx v1.16.0 (`UPSTREAM.md`). Its NOTICE requires derived
code to cite the libvpx source files.

## 1. Decision: port the decoder subset of govpx; libvpx stays the oracle

**Decision.** We port the decoder subset of govpx v0.5.3 into `go-avkit/vpx`.
Then we replace its DSP and plumbing step by step, starting from a measured
profile. We do not rewrite either decoder from the specifications.

1. **A port reaches parity on day one.** The ported code is the code that
   produces 373/0 today. The check is the vector suite plus a differential lane
   against govpx (§4, D0b).
2. **A rewrite must earn every vector again.**
   - govpx itself needed upstream fixes to make 32 more VP9 vectors match, and
     profiles 1 to 3 started decoding at the same time (go-avkit/decode#128).
   - The VP9 specification v0.7 is 167 pages of normative process, and the 376
     vectors exercise reference scaling (§5.16), high bit depth (§5.20) and the
     probability adaptation (§8.4). Source: its contents pages, which were
     opened.
3. **Speed: no claim either way.** This document does not claim that the
   parsing and control code is cheap. The 4272 µs floor in §0 suggests it is
   not. The M0 profile decides what gets rewritten, and a rewrite of any stage
   is allowed when the profile shows a gap.

**The correctness contract.**

- **Valid streams: a bound of 0.** The output must equal the integer decoding
  process of the specifications (VP9 v0.7 §8; RFC 6386 with its reference
  decoder, Attachment One, §20).
  - The reason is drift. Any difference in a reference picture propagates
    through motion compensation into every later inter frame until the next key
    frame. An error bound per picture is therefore not a bound on the stream.
  - Reordering the integer arithmetic is allowed when a range proof shows it
    exact (§3). Changing the result is not.
- **Invalid streams: no bound on the pictures.** Memory safety, no crash, and
  the same error class as before (§4).

The oracles are libvpx, through the md5 of every picture in the 376 vectors,
and, for each kernel, a portable Go reference ported from the libvpx C function
it replaces (cited by path).

## 2. Layout: one module, go-avkit/vpx

```
go-avkit/vpx                 NEW module (BSD-3-Clause)
  vp8/                       public VP8 decoder
  vp9/                       public VP9 decoder
  internal/pixel             ported from govpx internal/pixel (goav1-derived); shrinks as kernels land
  internal/frame             bordered frame buffers, ref-counted picture pool
  internal/rowmt             row/tile worker synchronisation
  internal/bool              wide-window bool decoder (VP8 and VP9)
  third_party/...            notices (§2.1)
go-avkit/vp8, go-avkit/vp9   unchanged: header parsers, no dependencies
go-avkit/boolcoder           unchanged
go-videodsp/kernels          + vpx, vp8, vp9 kernel packages (§3)
go-avkit/decode              unchanged API; imports go-avkit/vpx/vp8 and /vp9
```

**Why one module.** Both decoders share `internal/pixel`, frame buffers and
threading. A single module keeps these `internal`, so no public package exists
only to be deleted later.

- `internal/pixel` can shrink to nothing without an API change.
- `go-avkit/vp8` and `go-avkit/vp9` stay header-only and dependency-free.
  `go-avkit/vpx` may import them for the header parse; decode keeps its own
  until D1.

**The wide bool decoder** lives in `vpx/internal/bool`, not in boolcoder. It is
hot-path code shaped for the two decoders. boolcoder stays the small, general
module it is now. If a third consumer appears, the reader moves to boolcoder,
which is the lowest shared library.

### Public decoder API

The API covers everything decode uses today (§0), so step D0c is an import swap.

```go
type Options struct {
    MaxWidth, MaxHeight int // refuse a frame above either (ErrFrameRejected); 0 = codec max
    Threads             int // <= 1: serial
    RowMT               bool // VP9 only: row-parallel within a tile
}
func New(o Options) (*Decoder, error)
func (d *Decoder) DecodeWithPTS(packet []byte, pts uint64) error
func (d *Decoder) NextFrame() (*Picture, bool)        // pictures in output order; one call per shown frame
func (d *Decoder) LastFrameCorrupted() (bool, error)  // -> Frame.Corrupt
func (d *Decoder) Close() error
// Picture: strided planes, BitDepth, subsampling, PTS; Release() (F1, below)
// errors: ErrNotImplemented, ErrFrameRejected, ErrClosed, ErrInvalidData, ErrNeedKeyFrame
```

The method names and sentinel meanings are govpx's, so `classifyVPX` keeps its
table and changes only its imports.

**Threads** is the `Options.Threads` and `RowMT` pair. VP9 uses tile-parallel
plus row-MT; VP8 uses a macroblock-row pipeline. Both are built on
`internal/rowmt`.

**Recycle and picture lifetime (F1).** decode's contract is an owned `Frame` per
picture. Without Recycle, each picture is therefore an allocation. `DecodeInto`
would only move the copy, because a shown picture is also a reference picture,
and `show_existing_frame` outputs a picture the decoder still holds.

F1 instead adopts the scheme of go-avkit/h265, a ref-counted
`DecodedPicture.Release()` (`recycle.go:191`, `output_lifetime_test.go`):

- **Inside the decoder.** `Picture` holds a reference to its frame buffer, and
  `Release` returns it to the `internal/frame` pool once neither the
  reference-frame slots nor the caller hold it.
- **In decode.** Recycle wraps this. With Recycle, decode hands out frames
  backed by released pictures instead of packing a copy. Without Recycle, decode
  keeps its owned copy, and its memory stays proportional to the pictures
  output.

F1 is therefore measured **with Recycle**.

### 2.1 Licence notices, per module

go-avkit modules are BSD-3-Clause (`go-avkit/vp9/LICENSE`, read), and govpx is
BSD-3-Clause.

**go-avkit/vpx:**

- *govpx.* Its files carry no per-file headers. So the port **adds** the govpx
  copyright line to each derived file, and ships govpx's `LICENSE` and `NOTICE`
  as `third_party/govpx/`.
- *libvpx.* `LICENSE.libvpx` and `PATENTS.libvpx` go in `third_party/libvpx/`.
  Derived files cite their libvpx source file, as govpx's NOTICE requires.
- *goav1.* goav1's `LICENSE` and `NOTICE` go in `third_party/goav1/`. Its
  `PATENTS` file, the AOM patent licence, goes **at the module root** for as long
  as any goav1-derived code remains in the module.
- These notices are never removed from a file that still derives from govpx.

**go-videodsp/kernels:** every VPx kernel whose portable reference is a
line-by-line port of libvpx C cites its source file. The module then ships
libvpx's `LICENSE` and `PATENTS` under `third_party/libvpx/`, plus a `PATENTS`
at its root.

**go-avkit/decode:** no derived code, so no new notices.

## 3. Kernels for go-videodsp/kernels

### 3.1 Convolution (read)

**VP9**, VP9 v0.7 §8.5.2, p. 87:

```
intermediate[r][c] = Clip1(Round2(s, 7))      // horizontal pass
pred[r][c]         = Clip1(Round2(s, 7))      // vertical pass
intermediateHeight = (((h - 1) * yStep + 15) >> 4) + 8
```

- The spec's `+ 15` is the worst case over fractional starting positions.
  libvpx computes the exact count with `+ y0_q4`
  (`vpx_dsp/vpx_convolve.c:179`).
- The extra rows are never read by the vertical pass, so the outputs are
  equal. A kernel may use either count.
- Each pass is `clip_pixel(ROUND_POWER_OF_TWO(sum, 7))` (`:22-107`), and the
  average is `ROUND_POWER_OF_TWO(dst + res, 1)` (`:192-204`).
- The filter tables are `vp9/common/vp9_filter.c:15-79`.

**VP8**, RFC 6386 §18.3: `clamp255((a + 64) >> 7)` after each pass, with 6
taps. libvpx: `vp8/common/filter.c:15-31` (tables) and `:33-109` (passes).

**HEVC** (`hevc.HPass8` and `VPass8`) keeps an unclipped 14-bit intermediate and
rounds at the weighting stage. **H.264** `mc.PutLuma` uses `+16 >> 5`, and its
centre position `j` takes the unclipped intermediate with `+512 >> 10`. Neither
kernel's arithmetic is reusable here.

**The shared go-asmgen builder** is "N-tap multiply-accumulate,
`Round2(·, R)`, clip to u8 between passes". It needs a **32-bit accumulator**:

- VP8's positive taps alone reach 160 × 255 = 40800 (half-sample row
  `{3, -16, 77, 77, -16, 3}`, `filter.c:15-31`), which overflows int16.
- The alternative is 16-bit saturating adds in a fixed order, with a written
  proof that no partial sum saturates for any tap row and any 8-bit input.

What it covers:

| codec | taps | R | covered |
|---|---|---|---|
| VP8 | 6 | 7 | fully |
| VP9 | 8 | 7 | fully |
| H.264 | 6 | 5 | only the 1-D half-sample positions (`b`, `h`); `j` is not covered |

### 3.2 Inverse transform (read)

**Rounding.** VP9 v0.7 §8.7.2, p. 100:

- The final rounding is `Round2(T[i], Min(6, n + 2))`.
- In **lossless** mode the WHT result is stored with **no** `Round2`.
- libvpx's shifts are at `inv_txfm.c:173`, `:345`, `:742` and `:1206`. Its
  constants are 14-bit cospi (`txfm_common.h:17`, `cospi_16_64 = 11585`).

**HEVC's** 7-bit matrix (`hevc.IDCT`) is not reusable.

**Lane widths.** `inv_txfm.h:24-59` makes int16 a **storage** width for valid
8-bit streams (18 bits at 10-bit, 20 bits at 12-bit). It does not make int16 an
arithmetic width.

- `idct4_c` forms `(input[0] + input[2]) * cospi_16_64` (`inv_txfm.c:138-139`).
  The sum before the multiply can reach 17 bits.
- So every multiply-accumulate is **widened**: `PMADDWD` on AVX2 and
  `SMULL`/`SMLAL` on NEON, with a 32-bit accumulator, then the round-shift by
  14, then narrowing.
- `SQRDMULH` / `PMULHRSW` is exact only for a single product of in-range
  operands. It may be used only where a range proof shows exactly that.
- Each add-then-multiply in a kernel needs a written range proof, kept next to
  the kernel's portable reference.

**VP8.** `sinpi8sqrt2 = 35468` (`vp8/common/idctllm.c:27`) does not fit int16,
and the C truncates with `>> 16`.

- SIMD uses the `PMULHW` add-back: multiply by `35468 - 65536` and add the input
  back.
- `cospi8sqrt2minus1 = 20091` (`:26`) uses `PMULHW` plus the input in the same
  way.

**Two in-tree behaviours already differ on invalid input.** govpx's scalar
`idct8` narrows each stage to int16 (`internal/vp9/dsp/idct8.go:36`, the same as
libvpx's `int16_t step[]`). Its SIMD path computes in Int32
(`idct_core_simd.go:26`). On out-of-range coefficients the two can differ. §4
therefore does not require identical pictures on invalid input.

### 3.3 Loop filter (read)

**One shared kernel.** VP8's `vp8_filter` (`vp8/common/loopfilter_filters.c:45-88`)
and VP9's `filter4` (`vpx_dsp/loopfilter.c:80-110`) are the same arithmetic.
Both masks are 0/−1 byte values:

- VP8 builds a 0/1 flag and returns `mask - 1`;
- VP9 builds a 0/−1 accumulator and returns `~mask`.

One `Filter4` kernel therefore serves both codecs.

**VP9 only:**

- `filter8` (`:162-180`) and `filter16` (`:235-282`);
- the flat masks (`:48`, `:61`);
- the `_dual` entry points (`:112-354`);
- high bit depth from `:429`.

**VP8 only:**

- the macroblock-edge filter (`:138`), whose taps are `(27*w + 63) >> 7`,
  `18` and `9` (RFC 6386 §15.3);
- the simple filter (`:238-300`).

H.264's `lf.Deblock*` shares the edge gather/transpose builders, not the
arithmetic.

### 3.4 What goes where

| package | kernels | first 8-bit; then |
|---|---|---|
| `kernels/vpx` | `Filter4` H/V (+dual); convolve copy/avg (reuse `pix` if it has a `(a+b+1)>>1` average; inferred, checked at K2) | — |
| `kernels/vp9` | `Convolve8{H,V,HV}` put/avg, w ∈ {4..64}; scaled `Convolve8`; `LPF{H,V}{8,16}[Dual]`; `IDCT{4,8,16,32}Add` with eob variants, `IADST{4,8,16}`, `IWHT4x4Add`; the 10 intra predictors, 4 to 32 | `[]uint16` + `bd` |
| `kernels/vp8` | `SixTap*`, `Bilinear*`; `MBFilter{H,V}`, `SimpleFilter{H,V}`; `IDCT4x4Add`, DC-only, `IWalsh4x4`; intra 16x16/8x8 and 10 `B_*` 4x4 modes | — |

**Reused from kernels:**

- the `cpu` dispatch;
- the bounds-once and `Try*` convention;
- zero allocations;
- NEON then AVX2;
- the go-asmgen builders.

**NEON instructions needed.** These are checked against the go-asmgen gap
registry (design.md §1): `SMULL`/`SMLAL`, `RSHRN`/`SQRSHRUN`, `URSHR`, `UABD`,
`UADDL`/`USUBL`, `SQADD`/`SQSUB` and `SQRDMULH`.

## 4. Migration of go-avkit/decode, and security

**Gates on every decode release:**

- **Vectors.** `TestLibvpxVectors` and `TestLibvpxVectorsThreaded` give **373
  match / 3 refused / 0 differ**, plain and with `GOEXPERIMENT=simd`, on amd64
  and arm64.
- **API.** `apidiff` against the previous tag reports no change.
- **Supply chain.** `govulncheck` passes.
- **Fuzzing.** The fuzz targets below pass, with their corpus committed.

**The differential lane (D0b to T1)** runs govpx and `go-avkit/vpx` side by
side:

- *The 376 vectors:* identical pictures, frame by frame.
- *Range-checked inputs:* identical pictures. These are fuzz inputs that pass
  libvpx's range checks; the harness rejects an input when any coefficient
  leaves the `inv_txfm.h` ranges.
- *Every other invalid input:* no crash, and the same error class
  (`classifyVPX`). The pictures may differ (§3.2).

| step | what changes | gate added |
|---|---|---|
| D-1 | decode bumps govpx v0.5.2 → v0.5.3 | vectors |
| D0a | `go-avkit/vpx` v0.1.0: the port, its own vector suite (decode's `vpxfetch` list and md5s), and the notices of §2.1 | vectors in vpx |
| D0b | decode adds the test-only differential lane | lane green |
| D0c | decode switches to `go-avkit/vpx`; the two govpx-typed tests are rewritten | **Corrupt test**: a vector with a damaged frame yields `Frame.Corrupt`. **Size cap**: a frame above `MaxWidth`/`MaxHeight` is refused with `ErrOverLimit` before any allocation. **Threads floor**: crowd_run t2 ≤ 0.8 × t1 and t4 ≤ govpx's t4 × 1.05 (VP9 4-tile 2745, VP9 1-tile 3448, VP8 3601 µs), so a port that silently runs single-threaded fails |
| D1 | decode's `vp9Frames`, `checkVPX` and `bitReader` are replaced by `vp9.SplitSuperframe` and `vp9.ParseHeader` | a malformed superframe index stays **one frame**, as at `vpx.go:325-337`, with a test per malformation (bad size bytes, zero-size frame, sum ≠ length). If the stricter `SplitSuperframe` is kept, the change of behaviour is stated in the release notes |
| F1, K*, B1, T1 | §5 milestones; decode bumps the dependency each time | vectors, lane |
| D2 (after T1) | lane removed; govpx leaves `go.mod`; README, landing page and docs updated; `Config.Threads` doc and the "profile 0" vs "profiles 0-3" text fixed | — |

### Security

- **Fuzz targets with committed corpora:**
  - the `internal/bool` reader, including reads past the end, which must return
    the defined padding behaviour (zeros, as libvpx's reader does; inferred,
    `bitreader.h` is opened at B1) and never index out of bounds;
  - each decoder, fed packets;
  - the frame pool, fed a random sequence of decode, `NextFrame`, `Release` and
    double `Release` calls;
  - **asm against the portable reference**, a differential fuzz per kernel over
    random blocks, strides and edge positions.
- **32-bit overflow.** VP9 frame sizes reach 65536 × 65536. A bordered 12-bit
  4:4:4 buffer is about (65536 + 2·160)² × 2 bytes × 3 planes ≈ 2.6 × 10¹⁰
  bytes, which is more than 2³¹.
  - All size arithmetic is done in `uint64` and checked against `MaxWidth` /
    `MaxHeight` and a byte cap before allocation.
  - A test on `GOARCH=386` and `GOARCH=arm` asserts the refusal.
  - Bomb tests run under `GOMEMLIMIT` and `ulimit -v`.
- **Motion vectors.** MVs are clamped (VP9 v0.7 §6.5.3–6.5.5; libvpx's border
  extension) before any kernel call. The Go wrapper proves the source rectangle,
  including the filter taps, lies inside the bordered buffer before entering
  asm. A test drives extreme MVs on minimum-size frames.

## 5. Milestones (protocol, then targets derived from M0)

**Protocol for every timing:**

- crowd_run 1080p, 300 frames, as in #125;
- one pinned core, interleaved rounds;
- 1-minute load under 8;
- libvpx (`ffmpeg -threads 1`) measured in the same session;
- results in µs per frame, plus the stage table of the flat profile.

**Order.** The algorithmic change (the copy removal, F1) comes before the
assembly steps. After that, each codec goes in descending order of its measured
share. For VP8 that is the loop filter before tokens (30% before 20%).

| # | milestone | exit criterion |
|---|---|---|
| M0 = D0c | port in place | VP9 1-tile ≤ 7645, VP8 ≤ 5275 (govpx + 2%); D0c threads floor; **flat profile table** for port and libvpx committed in `docs/perf/` |
| F1 | ref-counted `Picture.Release`, frame pool, decode Recycle on top | with Recycle: copy/alloc stage ≤ 1% of the profile; B/op per 300 frames ≤ 20 MB; µs/frame target = M0 − M0's copy/alloc stage time |
| K1 | loop filter: `vpx.Filter4`, VP9 `LPF*`, VP8 MB and simple filters | each codec's loop-filter stage ≤ 1.2 × libvpx's same stage; whole-frame target = previous − (M0 stage − 1.2 × libvpx stage) |
| B1 | `internal/bool` wide reader | bool/token stage ≤ 1.2 × libvpx's |
| K2 | convolution (VP9 `Convolve8*`, VP8 `SixTap*`/`Bilinear*`) | inter-prediction stage ≤ 1.2 × libvpx's |
| K3 | itx | itx stage ≤ 1.2 × libvpx's |
| K4 | intra, reconstruction add | those stages ≤ 1.2 × libvpx's |
| R1 | the remaining stages: modes/MV, other | **TBD from M0.** Each stage above 1.2 × libvpx in M0's table gets its own milestone with the same rule |
| K5 | high bit depth; `internal/pixel` empty; no hot path on Go SIMD | on the profile-2 10-bit vectors, µs/frame ≤ 1.3 × libvpx (same protocol, each vector's frames summed); the build without `GOEXPERIMENT=simd` within 3% of the build with it, on crowd_run 8-bit and on the profile-2 vectors |
| T1 | `internal/rowmt`: VP8 N-worker MB rows; VP9 high-bit-depth row-MT | crowd_run t2 and t4 (and the 10-bit profile-2 crowd_run encode for VP9): t4 ≤ 0.35 × t1 for VP9 4-tile, ≤ 0.45 × t1 for VP9 1-tile and VP8; the threaded vectors are 373/0 |
| M∞ | parity | t1 VP9 1-tile ≤ 2623, VP8 ≤ 2427 (libvpx x1); this closes #125 |

**Rules for targets:**

- The whole-frame number of each milestone is computed from M0's stage table.
  It is not guessed beforehand.
- A milestone that misses its target is still released if it is faster than the
  previous step. Its PR records the gap, and the gap stays open on #125.

**Withdrawn from revision 1:** the whole-frame targets (≤ 6400, ≤ 5000, …). They
did not follow from the profile shares (see the 4272 µs floor) and are replaced
by the stage rule above.

## 6. Bibliography (opened for this document)

- *VP9 Bitstream & Decoding Process Specification* v0.7, 22 February 2017.
  Opened: contents, §8.5.2 pp. 87–88, §8.7.2 p. 100.
- RFC 6386. Opened: contents, §7.3, §15.3, §18.3.
- libvpx `351a0abb3b9601002a6cd9a22fdae8889c0131dc`:
  - `vpx_dsp/vpx_convolve.c`, `vpx_dsp/loopfilter.c`, `vpx_dsp/inv_txfm.c`,
    `vpx_dsp/inv_txfm.h`, `vpx_dsp/txfm_common.h`;
  - `vp9/common/vp9_filter.c`;
  - `vp8/common/filter.c`, `filter.h`, `loopfilter_filters.c`, `idctllm.c`.
- govpx v0.5.3: root listing, `UPSTREAM.md`, `NOTICE`, `third_party/goav1/`,
  `internal/vp9/dsp/idct8.go`, line counts, and the `internal/pixel` import
  graph.
- go-avkit/decode `e59325a`: `vpx.go`, `go.mod`, README; issue #125.
- go-avkit/h265: `recycle.go:191`.
- go-videodsp/kernels: `docs/design/design.md`.

**Not opened, and to open at the milestone named:**

- `vpx_dsp/bitreader.h` and `vp8/decoder/dboolhuff.h` (B1);
- `vp9/decoder/vp9_decodeframe.c` and `vp8/decoder/threading.c` (T1);
- `vp9/common/vp9_reconintra.c` and `vpx_dsp/intrapred.c` (K4);
- `idct_core_simd.go:26` was cited by the reviewers and was not re-read here.
