TODO: There is a new issue regarding `i32x4.trunc_sat_f64x2_u_zero` (see https://github.com/ornicar/lila/issues/9623).

There were `feature_detection.wat` and [`feature_detection.wasm`](https://github.com/hi-ogawa/Stockfish/blob/emscripten/src/emscripten/misc/feature_detection.wat) in the repository but now they are removed, which was originally generated like below:

```wat
;;
;; Generate feature_detection.wasm
;;
;;   wat2wasm --version => 1.0.23
;;   wat2wasm --enable-simd -v feature_detection.wat -o feature_detection.wasm
;;   python -c 'print([*open("feature_detection.wasm", "rb").read()])'
;;   [0, 97, 115, 109, 1, 0, 0, 0, 1, 5, 1, 96, 0, 1, 123, 3, 2, 1, 0, 7, 8, 1, 4, 116, 101, 115, 116, 0, 0, 10, 15, 1, 13, 0, 65, 0, 253, 17, 65, 0, 253, 17, 253, 186, 1, 11]
;;

(module
  (func (export "test") (result v128)
    i32.const 0
    i32x4.splat
    i32.const 0
    i32x4.splat
    i32x4.dot_i16x8_s
  )
)
```
 
For verifing WASM SIMD capability of a javascript runtime, you can use `WebAssembly.validate` with the raw binary code of `feature_detection.wasm`:

```
const source = Uint8Array.from([0, 97, 115, 109, 1, 0, 0, 0, 1, 5, 1, 96, 0, 1, 123, 3, 2, 1, 0, 7, 8, 1, 4, 116, 101, 115, 116, 0, 0, 10, 15, 1, 13, 0, 65, 0, 253, 17, 65, 0, 253, 17, 253, 186, 1, 11]);
const ok = WebAssembly.validate(source);
```