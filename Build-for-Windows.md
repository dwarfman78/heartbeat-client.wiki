## Precondition

SFML must be built on windows with mingw.

## CMakeLists.txt

this directive must be added to CMakeLists.txt because sha256 need it to avoid the include of endian.h

`add_definitions("-D_MSC_VER")`
