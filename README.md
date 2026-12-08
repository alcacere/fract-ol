*This project has been created as part of the 42 curriculum by alcacere.*

<div align="center">

# fract-ol

**An interactive fractal explorer written in C with the MiniLibX graphics library.**

![42 Madrid](https://img.shields.io/badge/42-Madrid-000000?style=flat-square&logo=42&logoColor=white)
![Language](https://img.shields.io/badge/C-00599C?style=flat-square&logo=c&logoColor=white)
![Graphics](https://img.shields.io/badge/MiniLibX-X11-orange?style=flat-square)
![Norminette](https://img.shields.io/badge/norminette-passing-2ea44f?style=flat-square)

<!-- Add a screenshot here: ![Mandelbrot](docs/mandelbrot.png) -->

</div>

---

## Description

fract-ol draws fractals in a 1000×1000 window. Each pixel is mapped to a point on the complex plane, a sequence is iterated from that point, and the pixel is coloured by how fast the sequence escapes.

| Fractal | Formula | Notes |
| :--- | :--- | :--- |
| **Mandelbrot** | z ← z² + c, z₀ = 0, c = pixel | The classic set |
| **Julia** | z ← z² + c, z₀ = pixel, c fixed | `c` can come from the command line or follow the mouse |
| **Burning Ship** | z ← (\|Re z\| + i\|Im z\|)² + c | Bonus fractal |
| **Bifurcation** | xₙ₊₁ = r·xₙ(1 − xₙ), r ∈ [2.4, 4] | Logistic map diagram: the road to chaos |

Highlights:
- **Zoom follows the mouse:** the complex point under the cursor stays fixed while zooming.
- **Live Julia:** right-click to unlock, then move the mouse to change `c` in real time.
- **3 colour schemes**, adjustable iteration depth, and `-O3` builds for smooth redraws.

## Instructions

Requirements: Linux with X11 (`libx11-dev`, `libxext-dev`, `zlib1g-dev`). The Makefile expects [libft](https://github.com/alcacere/libft) in `./libft` and [MiniLibX](https://github.com/42Paris/minilibx-linux) in `./minilibx-linux`:

```bash
git clone https://github.com/alcacere/fract-ol.git
cd fract-ol
git clone https://github.com/alcacere/libft.git libft
git clone https://github.com/42Paris/minilibx-linux.git minilibx-linux
make
```

```bash
./fractol mandelbrot
./fractol burning_ship
./fractol bifurcation
./fractol julia -0.8 0.156     # real and imaginary parts of c, each in [-2, 2]
```

### Controls

| Input | Action |
| :--- | :--- |
| Mouse wheel | Zoom in / out at the cursor |
| Arrow keys | Move the view |
| `C` | Next colour scheme |
| `U` / `D` | More / fewer iterations (±5) |
| `R` | Reset zoom and position |
| Right click | Julia: lock / unlock `c` to the mouse |
| `Esc` or window close button | Quit |

## Project structure

```text
fract-ol/
├── Makefile
├── include/fractol.h
└── src/
    ├── main.c  init.c  events.c  cleanup.c  utils.c
    ├── fractal_sets.c         # Mandelbrot, Julia, Burning Ship iterations
    ├── render.c  render_fractals.c  render_bifurcation.c
    └── colors.c               # gradient and colour schemes
```

## Resources

- [MiniLibX documentation — harm-smits](https://harm-smits.github.io/42docs/libs/minilibx)
- [Mandelbrot set — Wikipedia](https://en.wikipedia.org/wiki/Mandelbrot_set) · [Julia set](https://en.wikipedia.org/wiki/Julia_set) · [Burning Ship](https://en.wikipedia.org/wiki/Burning_Ship_fractal) · [Logistic map](https://en.wikipedia.org/wiki/Logistic_map)

**Use of AI:** this README was drafted with AI assistance from the repository's code and reviewed by the author. All code was written by the author.
