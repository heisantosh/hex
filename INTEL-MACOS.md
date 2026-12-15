# Intel Mac changes

This is [anomalyco/hex](https://github.com/anomalyco/hex) with four small patches
so it builds and dictates on a 2019 Intel MacBook Pro. Everything else is
upstream `dev`.

## What it runs on

| | |
| --- | --- |
| Mac | MacBook Pro 16-inch (2019), `MacBookPro16,1` |
| CPU | Intel Core i9-9980HK (8 cores, AVX2, no AVX-512) |
| GPU | AMD Radeon Pro 5500M, 8 GB (RDNA1, Navi 14) + Intel UHD Graphics 630 |
| macOS | 26.7.3 (25G342) |
| Toolchain | Command Line Tools only — full Xcode is not installed |
| Hex | 3.8.1, `hex 3.8.1 · Local build · updates off` |

## The patches

### 1. Transcribe on the CPU (`src/parakeet.rs`)

Upstream's macOS path always loads the speech model on Metal. On this machine
the model loads and runs, but every transcript comes back empty — Hex reads that
as "no speech", drops the dictation, and pastes nothing.

ggml explains why at load:

```
parakeet: Metal device "MTL0" has no simdgroup matrix multiply (pre-Apple7 GPU);
          transcription may be incorrect and very slow
```

The Radeon Pro 5500M is pre-Apple7, so ggml falls back to legacy Metal kernels,
and on macOS 26.7.3 those produce nothing. It is not a regression in the current
pin: transcribe.cpp 0.4.1 (the version Hex 3.1.0 shipped with) fails the same
way, and no `GGML_METAL_*` knob recovers it — `TENSOR_DISABLE`,
`FUSION_DISABLE`, `GRAPH_OPTIMIZE_DISABLE`, `SHARED_BUFFERS_DISABLE`,
`BF16_DISABLE` and `CONCURRENCY_DISABLE` were all tried.

x86_64 macOS now loads the model with `Backend::Cpu` and accepts a `cpu` device;
Apple Silicon still uses Metal. Measured on this machine: 8 s of speech
transcribes in ~1.3 s with a warm model (~1.6 s from cold, ~0.3 s warm-up).

Trade-offs: no GPU use, and the streaming/live-partial paths need a GPU device,
so Hex transcribes whole clips instead of streaming words as you speak.

### 2. Keep Apple Intelligence off on Intel (`src/apple_intelligence.swift`)

The FoundationModels frameworks are in the macOS 26 SDKs, so upstream compiles
that bridge on any macOS 26 machine — but the on-device model is Apple-silicon
only. Every `import FoundationModels` and `@Generable` use is now guarded with
`arch(arm64)`, and availability answers "device not eligible" on x86_64.

### 3. Link the Command Line Tools' Swift runtime (`build.rs`)

Upstream adds only
`<developer-dir>/Toolchains/XcodeDefault.xctoolchain/usr/lib/swift{,/-5.5}/macosx`
to the linker's search and rpath. Without full Xcode that directory does not
exist, and linking fails on `swiftCompatibility56`,
`swiftCompatibilityConcurrency` and `swiftCompatibilityPacks`, which live in
`<developer-dir>/usr/lib/swift/macosx`. The build now adds whichever of the two
trees exists.

### 4. Build the app icon without `actool` (`scripts/build-app.sh`)

`actool` (Icon Composer) ships only with full Xcode. When it is missing the
script renders `Contents/Resources/AppIcon.icns` from
`app/AppIcon.icon/Assets/Image.png` with `sips` and `iconutil` instead, and the
bundle keeps the same icon as far as Finder and the Dock are concerned.

## Building and installing

```sh
./scripts/setup.sh
HEX_RELEASE_UNSIGNED=1 HEX_LOCAL_BUILD=1 ./scripts/install-app.sh
```

`HEX_RELEASE_UNSIGNED=1` ad-hoc signs the bundle (no Apple Developer team), and
`HEX_LOCAL_BUILD=1` stamps the version `Local build · updates off` and turns off
update checks. Replacing the app changes its code signature, so macOS resets its
**Microphone** and **Accessibility** grants — re-enable both after each install.

## Keeping up with upstream

The patches are one commit on this branch, and `dev` is untouched, so upstream
still fast-forwards:

```sh
git fetch origin dev
git switch dev && git merge --ff-only origin/dev
git switch intel-mac && git rebase dev
git push --force-with-lease fork intel-mac
```

## A bug worth reporting upstream

The empty-transcript Metal path is real, machine-independent, and hits every
Intel Mac with a discrete AMD GPU on current macOS: the model loads, runs, and
returns nothing, with only a warning in the log. Reporting it to
[anomalyco/transcribe.cpp](https://github.com/anomalyco/transcribe.cpp) is the
only route back to GPU transcription here.
