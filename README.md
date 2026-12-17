![image](kDOOM-Development.png)

<br>

## FREE Reverse Engineering Self-Study Course [HERE](https://github.com/mytechnotalent/kDOOM-Hacking)

<br>

# kDOOM Development

A FREE comprehensive step-by-step course on building kDOOM: a minimal Doom-format WAD engine in C and raylib, from an empty folder to the finished game.

> **Render revision:** the chapters for `render.h`, `render.c` and `main.c` (26-30 and 34) plus build/config references have been updated for kDOOM's current resolution-independent truecolor renderer, mipmapped/anisotropic filtering, dynamic lights, brightmaps, threaded column rasterization and GPU post-processing.

<br>

# FREE Book [Read Online](CHAPTERS/README.md)

<br>

# Required Skills

Students must have a working understanding of the following items:

- **Command Line Interface (CLI):** navigating directories and running make and gcc.

  - Training Link [HERE](https://www.freecodecamp.org/news/command-line-commands-cli-tutorial)

- **C Programming:** variables, control flow, functions, pointers, structs and arrays. Covered in the preambles.

- **Binary and Hexadecimal:** bits, bytes and two's complement. Covered in Preamble 2.

<br>

# Development Environment Setup

Everything installs natively. No VM is required.

### Windows

- **MSYS2** (provides MinGW-w64 gcc and windres). Install from <https://www.msys2.org/>.

- **GNU Make** (shipped with MSYS2 or via Chocolatey).

- **raylib 5.5 MinGW release** (vendored under vendor/).

Full setup instructions: [Preamble 0 - Setup](CHAPTERS/preamble-00-setup.md).

### Linux / macOS

Install raylib and a C compiler through your package manager, then run make.

<br>

# Datasheets & References

This repository includes the references needed for kDOOM development:

- **Doom WAD format** documentation (see CHAPTERS/appendix-02-wad-format.md)

- **Doom map lumps** reference (see CHAPTERS/appendix-03-map-lumps.md)

- **raylib** function reference (see CHAPTERS/appendix-01-raylib-functions.md)

The book's reference appendices live in [CHAPTERS/](CHAPTERS/README.md).

<br>

# Syllabus

## Preambles - kDOOM Foundations

### Preamble 0 - Setup
install GCC, Make and raylib 5.5, then build and run the finished kDOOM so you know your tools work before you write a single line.

-> Click [HERE](CHAPTERS/preamble-00-setup.md) to read the preamble.

### Preamble 1 - What Is a Computer?
know what the processor, memory, storage, files, programs and the operating system are, what compiling does, and what a game loop and "frames per second" mean, each tied to something kDOOM really does.

-> Click [HERE](CHAPTERS/preamble-01-what-is-a-computer.md) to read the preamble.

### Preamble 2 - Binary and Hexadecimal
read and convert numbers in decimal, binary and hexadecimal, understand how negative numbers are stored, and decode the first 12 bytes of `doom1.wad` by hand, including the little-endian byte order Doom uses.

-> Click [HERE](CHAPTERS/preamble-02-binary-and-hexadecimal.md) to read the preamble.

### Preamble 3 - The Terminal
move around folders, run programs with arguments, and read exit codes in PowerShell and Git Bash, and understand the PATH variable that lets you type `gcc` from anywhere.

-> Click [HERE](CHAPTERS/preamble-03-the-terminal.md) to read the preamble.

### Preamble 4 - Your First C Program
write, compile and run a C program; know what `#include`, `main`, `printf` and `return 0` mean; read compiler errors and warnings; and understand every option kDOOM's Makefile passes to GCC.

-> Click [HERE](CHAPTERS/preamble-04-your-first-c-program.md) to read the preamble.

### Preamble 5 - Variables and Types
declare variables of every type kDOOM uses (`int`, `float`, `char`, `bool`, `uint8_t`, `int16_t`, `int32_t`, `size_t`), know their sizes and ranges, and predict what happens on overflow and in conversions and casts.

-> Click [HERE](CHAPTERS/preamble-05-variables-and-types.md) to read the preamble.

### Preamble 6 - Operators and Expressions
read and write every kind of C expression kDOOM uses: arithmetic and `%`, comparisons, `&&` `||` `!` with short-circuiting, the bitwise operators, compound assignment, `++` and `--`, the conditional `?:` and the comma operator, and know how integer promotion and precedence decide the result.

-> Click [HERE](CHAPTERS/preamble-06-operators-and-expressions.md) to read the preamble.

### Preamble 7 - Control Flow
make programs choose and repeat with `if`/`else`, `for`, `while`, `do`-`while` and `switch`, leave loops and functions early with `break`, `continue` and `return`, and recognize each pattern in kDOOM's real loops.

-> Click [HERE](CHAPTERS/preamble-07-control-flow.md) to read the preamble.

### Preamble 8 - Functions
define and call functions with parameters and return values, tell declarations, definitions and prototypes apart, keep helpers private with `static`, write a recursive function like kDOOM's BSP walk, and document every function in kDOOM's Doxygen style within the 8-line rule.

-> Click [HERE](CHAPTERS/preamble-08-functions.md) to read the preamble.

### Preamble 9 - Arrays and Strings
store many values of one type side by side in memory, find any one of them by its number, and handle text the way C and the WAD format do.

-> Click [HERE](CHAPTERS/preamble-09-arrays-and-strings.md) to read the preamble.

### Preamble 10 - Pointers
understand addresses and pointers well enough to read every `*`, `&`, `->` and `const` in kDOOM, including pointer arithmetic over WAD bytes and tables of functions.

-> Click [HERE](CHAPTERS/preamble-10-pointers.md) to read the preamble.

### Preamble 11 - Structs, Enums and Typedef
group related values into records, give numbers names, and build records in one expression, exactly as the kDOOM headers do.

-> Click [HERE](CHAPTERS/preamble-11-structs-enums-typedef.md) to read the preamble.

### Preamble 12 - Memory
know where every object in a C program lives, how long it lives, and how kDOOM asks for and gives back memory with `malloc`, `calloc`, `realloc` and `free`.

-> Click [HERE](CHAPTERS/preamble-12-memory.md) to read the preamble.

### Preamble 13 - Many Files
understand how kDOOM's 13 `.c` files and 12 `.h` files become one program: the preprocessor, headers, `extern`, `static`, compiling, and linking with raylib and Windows.

-> Click [HERE](CHAPTERS/preamble-13-many-files.md) to read the preamble.

### Preamble 14 - The Standard Library
know every C standard library function kDOOM calls: its header, its exact signature, what the C11 standard says it does, and the kDOOM line that uses it.

-> Click [HERE](CHAPTERS/preamble-14-the-standard-library.md) to read the preamble.

### Preamble 15 - Make
understand what `make` does, read every line of the kDOOM Makefile, and write a Makefile of your own in the same style.

-> Click [HERE](CHAPTERS/preamble-15-make.md) to read the preamble.

### Preamble 16 - What Is raylib?
understand what a library is, what raylib 5.5 is made of, and how kDOOM finds it and links it into `kdoom.exe`.

-> Click [HERE](CHAPTERS/preamble-16-what-is-raylib.md) to read the preamble.

### Preamble 17 - The Window and the Game Loop
open a raylib window, draw frames in a loop, measure time, and understand how kDOOM runs its game at a fixed 35 ticks per second while drawing as many frames as the screen allows.

-> Click [HERE](CHAPTERS/preamble-17-the-window-and-the-game-loop.md) to read the preamble.

### Preamble 18 - Input
read the keyboard and mouse with raylib, understand exactly when a key counts as "down" or "pressed", and see why kDOOM latches presses between ticks.

-> Click [HERE](CHAPTERS/preamble-18-input.md) to read the preamble.

### Preamble 19 - Images and Textures
know the difference between a raylib `Image` and a `Texture2D`, upload pixels to the graphics card every frame, and draw them scaled into a rectangle, the way kDOOM shows its 320x200 picture.

-> Click [HERE](CHAPTERS/preamble-19-images-and-textures.md) to read the preamble.

### Preamble 20 - Sound
understand digital sound (samples, sample rate, sample size, channels), raylib's audio device, waves, sounds and sound aliases, volume and pan, and the layout of a Doom sound lump, so that Chapter 25 can turn Doom's sounds into raylib sounds.

-> Click [HERE](CHAPTERS/preamble-20-sound.md) to read the preamble.

### Preamble 21 - Maths for a 3D Game
learn the coordinates, angles, trigonometry, vectors, dot and cross products, interpolation and perspective projection that kDOOM uses, each with a worked numeric example and the kDOOM or Doom code that uses it.

-> Click [HERE](CHAPTERS/preamble-21-maths-for-a-3d-game.md) to read the preamble.

### Preamble 22 - What Is Doom?
understand the Doom data kDOOM plays: WAD files and their lumps, the map lumps and the BSP tree, the palette and colormaps, the picture formats, the 35 Hz tic, thing types and linedef specials, and where Ultimate Doom Builder and OTEX fit in.

-> Click [HERE](CHAPTERS/preamble-22-what-is-doom.md) to read the preamble.

### Preamble 23 - The Code Style
learn the exact rules every kDOOM source file follows, so you can read any file at a glance and write your own code the same way from Chapter 1 on.

-> Click [HERE](CHAPTERS/preamble-23-the-code-style.md) to read the preamble.

## Chapters - Building kDOOM

### Chapter 1 - The Project Skeleton
set up the kDOOM folder, the build recipe, the settings file and the Windows icon, so that one word, `make`, turns the source code into `kdoom.exe`.

-> Click [HERE](CHAPTERS/chapter-01-the-project-skeleton.md) to read the chapter.

### Chapter 2 - wad.h
write the header that describes one lump of a WAD file and declares every function the rest of kDOOM uses to read WAD files.

-> Click [HERE](CHAPTERS/chapter-02-wad-h.md) to read the chapter.

### Chapter 3 - wad.c
write the code that reads whole WAD files into memory, builds one table of every lump, and finds lumps by name.

-> Click [HERE](CHAPTERS/chapter-03-wad-c.md) to read the chapter.

### Chapter 4 - gfx.h
write the header that describes kDOOM's pictures, the two colour tables and every graphics function the rest of the game may call.

-> Click [HERE](CHAPTERS/chapter-04-gfx-h.md) to read the chapter.

### Chapter 5 - Patches and Textures
write the half of `src/gfx.c` that decodes Doom patches and builds wall textures from `PNAMES`, `TEXTURE1` and `TEXTURE2`.

-> Click [HERE](CHAPTERS/chapter-05-patches-and-textures.md) to read the chapter.

### Chapter 6 - Animations, Switches and Sprites
finish `src/gfx.c`: animated textures and flats, switch pairs, the sprite lookup and the public start-up function `gfx_init`, then see real Doom textures in a raylib window.

-> Click [HERE](CHAPTERS/chapter-06-animations-switches-sprites.md) to read the chapter.

### Chapter 7 - map.h
write the header that describes a loaded Doom map in memory: its vertices, sectors, sidedefs, linedefs, BSP segments, subsectors, nodes and things, and the functions that load a map and answer geometric questions about it.

-> Click [HERE](CHAPTERS/chapter-07-map-h.md) to read the chapter.

### Chapter 8 - Loading a Map
read the eight map lumps of a Doom map out of the WAD, turn every record into the in-memory types of `map.h`, and link them together with pointers.

-> Click [HERE](CHAPTERS/chapter-08-loading-a-map.md) to read the chapter.

### Chapter 9 - Map Geometry
answer the geometric questions the whole game asks about a map: which side of a line a point is on, which subsector and sector contain a point, where a path crosses a wall, and how far a point is from a wall.

-> Click [HERE](CHAPTERS/chapter-09-map-geometry.md) to read the chapter.

### Chapter 10 - The Thing Table
describe every monster, item, decoration, projectile and effect that kDOOM knows as one row of a constant table, and write the function that finds a row.

-> Click [HERE](CHAPTERS/chapter-10-the-thing-table.md) to read the chapter.

### Chapter 11 - mobj.h
declare the map object, the record that holds one live monster, item, projectile or effect, and the functions that create, move, hurt and remove it.

-> Click [HERE](CHAPTERS/chapter-11-mobj-h.md) to read the chapter.

### Chapter 12 - Spawning and States
write the part of `mobj.c` that creates objects, frees them, and animates them through their frame sequences once per tick.

-> Click [HERE](CHAPTERS/chapter-12-spawning-and-states.md) to read the chapter.

### Chapter 13 - Movement and Collision
write the code that decides whether an object may move to a new spot, so that walls, ledges, low ceilings and other solid objects stop it.

-> Click [HERE](CHAPTERS/chapter-13-movement-and-collision.md) to read the chapter.

### Chapter 14 - Sight, Shots and Damage
write the part of `mobj.c` that decides who can see whom, fires bullets and projectiles, hurts and kills objects, and blows things up.

-> Click [HERE](CHAPTERS/chapter-14-sight-shots-and-damage.md) to read the chapter.

### Chapter 15 - Monster AI
give every monster a brain: notice the player, walk toward it, choose between a claw and a fireball, and fire on the right frame.

-> Click [HERE](CHAPTERS/chapter-15-monster-ai.md) to read the chapter.

### Chapter 16 - player.h
write the header that describes one tick of player input (`ticcmd_t`), everything the game remembers about the player (`player_t`), what a weapon is (`weapon_t`), and the four functions the rest of kDOOM calls to run the player.

-> Click [HERE](CHAPTERS/chapter-16-player-h.md) to read the chapter.

### Chapter 17 - Player Movement
start `src/player.c` and write everything that moves the player: thrust from the ticcmd, momentum and friction, sliding along walls, jumping, gravity, the eye height and the weapon bob, plus the three public functions that create, reset and run the player.

-> Click [HERE](CHAPTERS/chapter-17-player-movement.md) to read the chapter.

### Chapter 18 - Weapons
write the weapon table and the code that switches weapons, runs the firing animation, spends ammo and fires bullets, melee hits and projectiles.

-> Click [HERE](CHAPTERS/chapter-18-weapons.md) to read the chapter.

### Chapter 19 - Pickups, Power-ups and Use
finish `src/player.c`: the table of everything the player can pick up and the functions that give it, the power-up timers, the use key, the tick of a living player, armor, and `player_absorb`, which turns incoming damage into lost health.

-> Click [HERE](CHAPTERS/chapter-19-pickups-powerups-use.md) to read the chapter.

### Chapter 20 - spec.h and the Specials Table
write the public header of the specials module and the top of `spec.c`: the constants, the record types, the table that describes every supported vanilla linedef action as one row of data, and the small helper functions that every action in the next chapters shares.

-> Click [HERE](CHAPTERS/chapter-20-specials-table.md) to read the chapter.

### Chapter 21 - Movers: Doors and Lifts
write the mover engine that moves every floor and ceiling one tic at a time, and on top of it every door and lift action.

-> Click [HERE](CHAPTERS/chapter-21-doors-and-lifts.md) to read the chapter.

### Chapter 22 - Floors, Ceilings, Crushers and Stairs
write every floor, ceiling, crusher, staircase and donut action, each one a few lines on top of the mover engine.

-> Click [HERE](CHAPTERS/chapter-22-floors-ceilings-crushers-stairs.md) to read the chapter.

### Chapter 23 - Lights and Sector Effects
make sector lights change when a line is triggered, make flickering, strobing, glowing and fire lights run every tick, hurt the player on nukage and slime, scroll wall textures and start the two timed doors.

-> Click [HERE](CHAPTERS/chapter-23-lights-and-sector-effects.md) to read the chapter.

### Chapter 24 - Triggers
connect the specials table to the world: run a special when a line is used, walked over or shot, flip and pop back switch textures, teleport, exit the level, run the boss-death rules, and write the six public functions of `spec.h`.

-> Click [HERE](CHAPTERS/chapter-24-triggers.md) to read the chapter.

### Chapter 25 - Sound
turn Doom's DMX sound lumps into raylib sounds and play them with distance volume and stereo panning.

-> Click [HERE](CHAPTERS/chapter-25-sound.md) to read the chapter.

### Chapter 26 - render.h and the Frame
write the renderer's public header, the data and constants every part of the renderer shares, and the camera maths that turns a point on the map into a column on the screen.

-> Click [HERE](CHAPTERS/chapter-26-the-frame.md) to read the chapter.

### Chapter 27 - Columns and Light
write the lowest layer of the renderer: read one pixel of a picture, darken it through a colormap (or smear it as fuzz), draw a whole vertical column of a wall or sprite, choose the right light table for a distance, and draw flat 2D patches such as the weapon in your hand.

-> Click [HERE](CHAPTERS/chapter-27-columns-and-light.md) to read the chapter.

### Chapter 28 - Walls and the BSP Walk
walk the map's BSP tree from the nearest space to the farthest and draw every visible wall, one screen column at a time, closing columns as solid walls fill them.

-> Click [HERE](CHAPTERS/chapter-28-walls-and-the-bsp-walk.md) to read the chapter.

### Chapter 29 - Floors, Ceilings and the Sky
fill the space above and below every wall column with a perspective-correct floor, a ceiling, or the sky.

-> Click [HERE](CHAPTERS/chapter-29-floors-ceilings-sky.md) to read the chapter.

### Chapter 30 - Sprites and Masked Walls
draw every monster, item and see-through wall in the right place, at the right size, hidden behind the right walls, from the farthest to the nearest.

-> Click [HERE](CHAPTERS/chapter-30-sprites-and-masked-walls.md) to read the chapter.

### Chapter 31 - The Automap
draw a top-down map of every wall the player has seen, in Doom's colours, with a white arrow for the player, into the same 8-bit framebuffer the 3D view uses.

-> Click [HERE](CHAPTERS/chapter-31-the-automap.md) to read the chapter.

### Chapter 32 - The Status Bar
draw the weapon in the player's hands and Doom's status bar (numbers, face, keys, arms), and choose the palette tint and power-up colormap for the frame.

-> Click [HERE](CHAPTERS/chapter-32-the-status-bar.md) to read the chapter.

### Chapter 33 - The Game
tie every module together into a game: load a map and spawn what belongs to the skill, advance the world one tick at a time in a fixed order, and handle exits, secret exits, death and restart.

-> Click [HERE](CHAPTERS/chapter-33-the-game.md) to read the chapter.

### Chapter 34 - main.c
write the program's entry point: read the command line and `kdoom.cfg`, open the raylib window, poll the keyboard and mouse, run the game at a fixed 35 ticks per second with smooth interpolated drawing, convert the 8-bit framebuffer to colours and show it in the largest 4:3 rectangle of the window.

-> Click [HERE](CHAPTERS/chapter-34-main-c.md) to read the chapter.

### Chapter 35 - The Complete Game
build the finished kDOOM from a clean folder, run it, check every feature in the game, play your own Ultimate Doom Builder map with OTEX, and see the whole architecture at once.

-> Click [HERE](CHAPTERS/chapter-35-the-complete-game.md) to read the chapter.

## Appendices

- **Appendix 1 - Every raylib Function kDOOM Calls** -> Click [HERE](CHAPTERS/appendix-01-raylib-functions.md) to read.

- **Appendix 2 - The WAD Format** -> Click [HERE](CHAPTERS/appendix-02-wad-format.md) to read.

- **Appendix 3 - The Map Lumps** -> Click [HERE](CHAPTERS/appendix-03-map-lumps.md) to read.

- **Appendix 4 - Graphics Formats** -> Click [HERE](CHAPTERS/appendix-04-graphics-formats.md) to read.

- **Appendix 5 - Linedef Specials** -> Click [HERE](CHAPTERS/appendix-05-linedef-specials.md) to read.

- **Appendix 6 - Thing Types** -> Click [HERE](CHAPTERS/appendix-06-thing-types.md) to read.

- **Appendix 7 - C Operator Precedence** -> Click [HERE](CHAPTERS/appendix-07-c-operator-precedence.md) to read.

- **Appendix 8 - The Code Style** -> Click [HERE](CHAPTERS/appendix-08-code-style.md) to read.

- **Appendix 9 - Debugging** -> Click [HERE](CHAPTERS/appendix-09-debugging.md) to read.

- **Appendix 10 - Troubleshooting** -> Click [HERE](CHAPTERS/appendix-10-troubleshooting.md) to read.

- **Appendix 11 - Glossary** -> Click [HERE](CHAPTERS/appendix-11-glossary.md) to read.

- **Appendix 12 - Sources** -> Click [HERE](CHAPTERS/appendix-12-sources.md) to read.

- **Appendix 13 - Exercises Index** -> Click [HERE](CHAPTERS/appendix-13-exercises-index.md) to read.

- **Appendix 14 - Credits** -> Click [HERE](CHAPTERS/appendix-14-credits.md) to read.




<br>

# Credits

The engine is based on the original Doom by id Software. The kDOOM implementation and this book are by Kevin Thomas.

<br>

# License

[MIT](LICENSE)
