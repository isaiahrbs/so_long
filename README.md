# so_long

A small top-down 2D game in C: collect every item on the map, then reach the exit. Rendering uses MiniLibX on X11.

`42 Lausanne · C · Linux · MiniLibX`

## Overview

The game loads a map from a `.ber` text file, checks that it is valid, and opens a window sized to the map (64 px tiles). The player moves with the keyboard; the move count is printed in the terminal. Invalid maps must be rejected with an error before the game starts.

Map characters:

| Char | Meaning |
|---|---|
| `1` | wall |
| `0` | floor |
| `P` | player start (exactly one) |
| `C` | collectible (at least one) |
| `E` | exit (exactly one) |

```
111111
1PC0E1
111111
```

## Features

- `W` `A` `S` `D` to move, `Esc` or the window close button to quit
- Move counter printed after each move
- The exit is hidden until every collectible is picked up; stepping on it then ends the game
- Map validation with error messages, plus a set of valid and invalid test maps in `maps/`

## How it works

**Loading** (`open_grid.c`, `load_grid.c`). The file is read line by line with my `get_next_line`. A first pass counts lines, a second fills a `char **grid`.

**Validation** runs before any window is created:
- `check_grid`: top and bottom rows are all walls, every row starts and ends with `1`, and only `01CEP` characters are present.
- `map_size`: every row has the same length (the map is rectangular).
- `check_elems`: exactly one `P`, one `E`, and at least one `C`.
- `flood_grid`: path check (below).

**Path check with flood fill** (`flood_grid.c`). `fill` starts at the player and recursively visits the four neighbours. It marks floor as `F`, collectibles as `T`, and counts each `C` and `E` it reaches. If the counts do not match the totals in the map, some item is unreachable and the map is rejected. Then `fill_back` walks the same area and restores the original characters, so the grid can be reused for the game without making a copy.

**Game loop** (`main.c`, `controls*.c`, `draw_grid.c`). `mlx_hook` registers a key handler and a close handler, then `mlx_loop` takes over. Each move function checks the target tile, updates the player position and the counters, and `draw_grid` redraws the map with the five XPM textures from `textures/`.

## Build & run

Requirements: Linux with X11 development headers, and MiniLibX. MiniLibX is not committed; clone it where the Makefile expects it:

```sh
sudo apt install libx11-dev libxext-dev libbsd-dev
git clone https://github.com/42Paris/minilibx-linux.git libraries/minilibx-linux
make
./so_long maps/valid/map1.ber
```

Other rules: `make clean`, `make fclean`, `make re`.

## Project structure

```
so_long/
├── Makefile
├── inc/so_long.h
├── res/
│   ├── main.c                      argument check, window setup, mlx loop
│   ├── open_grid.c, load_grid.c    read the .ber file
│   ├── check_grid.c, check_elems.c validation
│   ├── flood_grid.c                reachability check
│   ├── controls.c, controls_utils.c movement and win condition
│   ├── draw_grid.c, textures.c     rendering
│   └── get_pos.c, utils.c
├── maps/valid, maps/invalid        test maps
├── textures/                       XPM sprites
└── libraries/libft/                my Libft
```

## What I learned

- Flood fill as a reachability test, and restoring the grid afterwards instead of duplicating it.
- Event-driven programming: the program gives control to `mlx_loop` and only reacts through hooks.
- Writing many small invalid maps to test each validation rule separately.
- Freeing the grid on each validation error path, before any window exists.
