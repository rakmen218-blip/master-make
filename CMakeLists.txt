cmake_minimum_required(VERSION 3.10)
project(MagicDemo C)

# 1. Specify C standard
set(CMAKE_C_STANDARD 99)

# 2. Find all source files automatically
file(GLOB_RECURSE SRC_FILES src/*.c)

# 3. Include directories automatically
include_directories(${CMAKE_SOURCE_DIR}/inc/msg)

# 4. Create the executable
add_executable(main ${SRC_FILES})
