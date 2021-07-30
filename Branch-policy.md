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
| [`emscripten-237ed1ef-2.0.26`](https://github.com/hi-ogawa/Stockfish/tree/emscripten-237ed1ef-2.0.26) | Currently active branch. Upstream `237ed1ef` is some commits after Stockfish 14. npm package will be `stockfish-nnue.wasm@1.0.0` |
| [`emscripten`](https://github.com/hi-ogawa/Stockfish/tree/emscripten) | Same as [`emscripten-76daa88c-2.0.11`](https://github.com/hi-ogawa/Stockfish/tree/emscripten-76daa88c-2.0.11). I will keep this branch as it is since there exists public URL referencing this branch. |
| [`master`](https://github.com/hi-ogawa/Stockfish/tree/master) | Same as upstream's master |
