# Backend ABI Runtime Contract

Go host loads a native shared library (DLL/SO/DYLIB) via purego. Backend library must export stable symbols listed in `docs/abi.md`.

Required exports for current runnable host path:

- `goopencv_mat_new(rows: i32, cols: i32, type: i32) -> u64`
- `goopencv_mat_delete(handle: u64) -> i32`
- `goopencv_mat_rows(handle: u64) -> i32`
- `goopencv_mat_cols(handle: u64) -> i32`
- `goopencv_mat_type(handle: u64) -> i32`
- `goopencv_mat_clone(handle: u64) -> u64`
- `goopencv_imgproc_cvt_color(src: u64, dst: u64, code: i32) -> i32`
- `goopencv_imgproc_resize(src: u64, dst: u64, width: i32, height: i32) -> i32`

Error codes:

| Code | Meaning |
|---:|---|
| 0 | OK |
| 1 | invalid argument |
| 2 | invalid handle |
| 3 | out of memory |
| 4 | OpenCV error |
| 5 | unsupported |

Rules:

- Handles are opaque `uint64` values from native backend.
- `0` handle is invalid/null.
- Backend owns OpenCV object memory.
- Go owns high-level wrapper lifecycle and calls delete once.
- Backend must export plain C linkage (`extern "C"`) functions.
- No C++ exception may cross boundary; backend catches and returns error code.
