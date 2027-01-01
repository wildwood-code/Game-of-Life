# Game of Life

This C++ program implements a simple zero-player game known as
Conway's Game of Life (CGoL). CGoL was devised by John Horton Conway in
1970.  [Wikipedia](https://en.wikipedia.org/wiki/Conway's_Game_of_Life)

This implementation is built with C++17 and wxWidgets.

![Screenshot](docs/screenshot.png)

## Features
- **Graphical controls:** The user interface uses graphical icons for controlling the game play.
- **Click to toggle cells:** Individual cells may be toggled by clicking on the grid.
- **Add common structures:** Common structures (gliders, etc.) may be added with a right-click on the grid.
- **Hotkeys:** All game functions may be controlled with hotkeys.
- **Pause/step:** The game may be paused and single-stepped.
- **Faster/slower:** Easily change game speed.
- **Flexible rules:** Use the standard B3/S23 rules or select different rules.
- **Save/load:** Save and reload your favorite custom games.
- **Clipboard snapshot:** Copy a CGoL grid snapshot to/from the clipboard.

## Building from Source

### Prerequisites
- C++17 compatible compiler (MSVC, GCC, or Clang)
- [CMake](https://cmake.org) 3.16 or newer
- [wxWidgets](https://wxwidgets.org) 3.2+

## License & Acknowledgments
- Released under the **MIT License** (see `LICENSE`).
