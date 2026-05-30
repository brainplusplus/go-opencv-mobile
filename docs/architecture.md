# Architecture

## Decision

go-opencv-mobile is a real Go library at module path `github.com/brainplusplus/go-opencv-mobile`.

It must remain CGO-free. OpenCV compute runs in a native shared library (DLL/SO/DYLIB) loaded via purego. Public API is Go-native but intentionally shaped after OpenCV.js concepts.

## Non-decision

`references/go-wasmcv` is a contract seed. Its generated WIT bindings model guest modules importing host OpenCV functions, while go-opencv-mobile runs the inverse direction: Go host calling OpenCV native backend via purego. Reuse names, resources, module boundaries, and enum coverage; do not expose generated WIT/CM types in public API.

## Layers

1. Public package `github.com/brainplusplus/go-opencv-mobile`
   - `Runtime`
   - `Mat`
   - OpenCV.js-like types: `Point`, `Size`, `Rect`, `Scalar`
   - operations: `CvtColor`, `Resize`, then broader OpenCV modules

2. Internal runtime host
   - purego loads native shared library (DLL/SO/DYLIB)
   - Windows: `syscall.LoadLibrary` + `GetProcAddress`
   - Unix: `purego.Dlopen` + `Dlsym`
   - module lifecycle
   - memory and pointer marshalling
   - error-code translation

3. Internal ABI spec
   - stable flat exports like `goopencv_mat_new`
   - plain C linkage (`extern "C"`)
   - no embind, no JS glue, no DOM/browser dependencies

4. Backend native build
   - C++ OpenCV ABI library with explicit C-style exports
   - built per platform: MSVC (Windows), GCC/Clang (Linux), Clang (macOS)
   - generated Go bindings for broad coverage

## ABI principles

- Handles cross boundary as integers.
- Buffers cross boundary as pointer+length.
- API returns explicit error codes.
- Go owns high-level lifecycle.
- Native backend owns OpenCV object memory.
- No OpenCV C++ object layout exposed to Go.

## Full-feature path

Full feature means broad OpenCV module coverage via generated ABI bindings, not hand-written wrappers for every symbol.

Planned coverage groups:

- core: `Mat`, scalar/vector types, arithmetic, array ops
- imgcodecs: read/write, encode/decode from bytes
- imgproc: color, resize, filters, threshold, morphology, contours
- features2d/calib3d: keypoints, matchers, transforms
- video/objdetect/dnn: separate build profiles if binary size/perf require it

## Verification strategy

- Go unit tests for lifecycle and error handling.
- ABI conformance tests against native library.
- Golden image tests comparing output bytes/statistics.
- Parity tests derived from OpenCV.js typings and examples.
- Memory leak tests: every handle allocated must be released.
