# Cub3D

![Language: C](https://img.shields.io/badge/language-C-blue)
![License: MIT](https://img.shields.io/badge/license-MIT-green)
![42 School](https://img.shields.io/badge/42-school%20project-black)

A small first-person 3D maze renderer in C, built with raycasting and MiniLibX.

## About

`cub3D` is a 42 school project inspired by Wolfenstein 3D. It reads a `.cub` map file, validates it, and renders the
maze from the player's point of view using the DDA raycasting algorithm, with different wall textures per
direction and configurable floor and ceiling colours.

This project was done as a pair with **Resul Aydoğmuş**. Going by the commit history, Resul worked mainly on map
file parsing and map checking (`srcs/parsing`), while Batuhan Kıskaç worked on the engine (raycasting, player
movement, rendering), validation and the build setup; the parsing code was shared between both.

## Features

- Raycasting engine using DDA, with textured walls (north, south, east and west textures).
- Floor and ceiling colours from RGB values in the map file.
- Player movement forward, backward and sideways (`W`, `A`, `S`, `D`) and rotation with the arrow keys.
- Map validation: unknown or missing elements, multiple or missing players, and maps that are not enclosed by walls
  are rejected with an `Error` message.
- Sample valid and invalid maps in `map/`.

## Tech stack

- C, compiled with `cc -Wall -Wextra -Werror`
- MiniLibX (bundled in `mlx/`, X11 version) and a personal `libft`
- Make

## Build

Requires a Linux system with the X11 development libraries (`-lX11 -lXext`) and `zlib`.

```sh
git clone https://github.com/batuhankiskac/Cub3D.git
cd Cub3D
make
```

## Usage

```sh
./cub3D map/map_valid_simple.cub
```

Controls:

| Key | Action |
| --- | --- |
| `W` `A` `S` `D` | move |
| Left / right arrow | rotate |
| `Esc` or window close button | quit |

### Map format

```
NO ./textures/north.xpm
SO ./textures/south.xpm
WE ./textures/west.xpm
EA ./textures/east.xpm

F 80,60,40
C 120,180,220

11111111
10000001
10111001
100N0101
11111111
```

- `NO`, `SO`, `WE`, `EA`: paths to the wall textures (XPM).
- `F` and `C`: floor and ceiling colours as `R,G,B`.
- The grid uses `1` for walls and `0` for floor. A single `N`, `S`, `E` or `W` marks the player's start position
  and facing direction. The map must be closed by walls.

The files in `map/` named `map_invalid_*` demonstrate maps that are rejected (open map, double map, missing
element, multiple players, no floor, no textures).

## Project structure

```
include/cub3d.h        types and prototypes
srcs/parsing/          map file reading and RGB parsing
srcs/validate/         element, grid and perimeter validation
srcs/init/             data and MLX initialisation
srcs/engine/           raycaster, player movement and rotation, events, background
srcs/utils/            cleanup, colours, error printing
map/  textures/        sample maps and wall textures
libft/  mlx/           support libraries
```

## Credits

- Batuhan Kıskaç: raycasting engine, player, validation, build setup, parsing
- Resul Aydoğmuş: map parsing and map checking, error handling

## License

Released under the [MIT License](LICENSE). The bundled `mlx/` library keeps its own license (see `mlx/LICENSE`).
