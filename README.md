# ura tetris

<p align="center">
  <img src="assets/demo.gif" width="448" alt="tetris well and next piece">
</p>

Falling blocks written in Ura. The well is 10 by 20. Seven pieces drop from a shuffled bag. Full rows clear and raise the score.

Left and right move. Up rotates. Down soft-drops. Space hard-drops. P pauses. R starts a new run. Escape quits. W, A, S and D work like the arrows.

## Run

```
ura install
ura main.ura -O3
./main
```

Needs SDL2: `libsdl2-dev` on Debian and Ubuntu.

Open `assets/demo.mp4` for the full clip.

## Built with

| Tool | Used for |
|---|---|
| [Ura](https://github.com/uranest/ura) | the compiler |
| [core](https://github.com/uranest/core) | Ura standard library: Array, String, io, time, Heap arena |
| [graphics](https://github.com/uranest/graphics) | window, color and events over SDL2 |
| [cstd](https://github.com/uranest/cstd) | C standard library bindings |
| [SDL2](https://github.com/libsdl-org/SDL) | the window, keys and pixels under graphics |

More about Ura: [uranest.github.io/website](https://uranest.github.io/website)
