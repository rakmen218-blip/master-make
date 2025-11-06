cmake_minimum_required(VERSION 3.10)
project(MagicDemo C)

# 1. Specify C standard
set(CMAKE_C_STANDARD 99)

# -----------------------------------------------------------------------------
# Automatically collect source and header files
# -----------------------------------------------------------------------------
file(GLOB_RECURSE SRC_FILES
    "${CMAKE_SOURCE_DIR}/src/*.c"
)

file(GLOB_RECURSE HEADER_FILES
    "${CMAKE_SOURCE_DIR}/inc/*.h"
)

# -----------------------------------------------------------------------------
# Automatically find directories that contain headers
# -----------------------------------------------------------------------------
set(HEADER_DIRS "")
foreach(header ${HEADER_FILES})
    get_filename_component(DIR ${header} DIRECTORY)
    list(APPEND HEADER_DIRS ${DIR})
endforeach()
list(REMOVE_DUPLICATES HEADER_DIRS)

# -----------------------------------------------------------------------------
# Add include directories for compiler
# -----------------------------------------------------------------------------
include_directories(${HEADER_DIRS})

# 4. Create the executable
add_executable(main ${SRC_FILES})

add_custom_target(run
    COMMAND ./main
    DEPENDS main
    COMMENT "Running main executable"
)

# -----------------------------------------------------------------------------
# Optional: Custom build steps (like clean or flash)
# -----------------------------------------------------------------------------
add_custom_target(clean-all
    COMMAND ${CMAKE_COMMAND} -E rm -f main.elf
    COMMAND ${CMAKE_COMMAND} -E rm -rf CMakeFiles CMakeCache.txt
    COMMENT "Cleaning all build files"
)
