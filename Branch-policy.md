Due to the nature of this port (fast-moving and flakiness of many parts, including upstream stockfish, emscripten, wasm simd spec, etc...)
and also in the hope of merging this back to the upstream,
I decided to rebase commits on the upstream master when developing for the new version release.
I also change Github setting's default branch accordingly.

To make it easier to differentiate branches, I employ this branch naming convention:

`emscripten-<rebase top of upstream commit>-<emsdk/emscripten version to be used>`.

Currently, there exist four notable branches as follows:


| Branch | Detail |
| ------ | ------ |
| [`emscripten-76daa88c-2.0.11`](https://github.com/hi-ogawa/Stockfish/tree/emscripten-76daa88c-2.0.11) | First version. Upstream `76daa88c` is a few commits before Stockfish 13. npm package is `stockfish-nnue.wasm@0.0.2`. |
| [`emscripten-237ed1ef-2.0.26`](https://github.com/hi-ogawa/Stockfish/tree/emscripten-237ed1ef-2.0.26) | Upstream `237ed1ef` is some commits after Stockfish 14. npm package is `stockfish-nnue.wasm@1.0.0-alpha.2`. |
| [`emscripten-1946a675-2.0.26`](https://github.com/hi-ogawa/Stockfish/tree/emscripten-1946a675-2.0.26) | This includes [another new NNUE architecrue update](https://github.com/official-stockfish/Stockfish/commit/d61d38586ee35fd4d93445eb547e4af27cc86e6b) after Stockfish 14. npm package is `stockfish-nnue.wasm@1.0.0-1946a675`. |
| [`emscripten-1946a675.smolnet-2.0.26`](https://github.com/hi-ogawa/Stockfish/tree/emscripten-1946a675.smolnet-2.0.26) | On top of `1946a675`, this version uses [Sopel97's 4x smaller net](https://github.com/hi-ogawa/Stockfish/pull/10). npm package is `stockfish-nnue.wasm@1.0.0-1946a675.smolnet`. |
| [`emscripten`](https://github.com/hi-ogawa/Stockfish/tree/emscripten) | Same as [`emscripten-76daa88c-2.0.11`](https://github.com/hi-ogawa/Stockfish/tree/emscripten-76daa88c-2.0.11). I will keep this branch as it is since there exists public URL referencing this branch. |
| [`master`](https://github.com/hi-ogawa/Stockfish/tree/master) | Same as upstream's master |
