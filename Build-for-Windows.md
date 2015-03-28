# How to build for Windows with mingw

## Precondition

SFML must be built on windows with mingw.

## CMakeLists.txt

Some directive must be added to CMakeLists.txt

`add_definitions("-D_MSC_VER") //sha256 need this to avoid endian.h include`
