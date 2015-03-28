# How to cross compile for openwrt

## Precondition

You need the openwrt cross compilator toolchain (available [here](http://downloads.openwrt.org/) for x86_64 linux)

SFML must have been cross compiled first, following the same method and the resulting .so put in the extlibs folder inside the project folder according to CMakeLists.txt link_directories value.

In order to cross compile SFML for openwrt you need to exclude graphics/windows and audio modules from CMake configuration. At the moment (2015-04) you need to use the following [branch](https://github.com/LaurentGomila/SFML/tree/feature/selective_building) to do so and the -DSFML_BUILD_XXX:BOOL=FALSE option to disable the configuration for the XXX module.

## Set environment variables

`export PATH=$PATH:path_to_openwrt_toolchain/toolchain-mips-xxx/bin`

`export STAGING_DIR=path_to_openwrt_toolchain`

## Configure CMAKE_FIND_ROOT_PATH

Edit the toolchain.cmake file according to your environment, for example:
`set ( CMAKE_FIND_ROOT_PATH /home/john/dev/toolChain/toolchain-mips-xxx )`

## Execute CMake with toolchain file

`cd path_to_project &&`
`cmake -DCMAKE_TOOLCHAIN_FILE=path_to_toolchain.cmake_file .`

## Make

`make`

you should be good to go now.

## Note

At the moment, the toolchain provided by openwrt does not fully support C++11 features, i had to remove the use of the to_string method for instance (replacing it with osstringstream)

# How to build for Windows with mingw

## Precondition

SFML must be built on windows with mingw.

## CMakeLists.txt

Some directive must be added to CMakeLists.txt

`
add_definitions("-D_MSC_VER") #sha256 need this to avoid endian.h include

#if sfml is used statically
add_definitions("-DSFML_STATIC") 

target_link_libraries(heartbeat_client sfml-network-s)
target_link_libraries(heartbeat_client sfml-system-s)
target_link_libraries(heartbeat_client winmm)
target_link_libraries(heartbeat_client ws2_32)
target_link_libraries(heartbeat_client sfml-main)
`