cmake_minimum_required(VERSION 4.0.2)
project(cexperiments LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 26)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

set(VSTD_SOURCE_DIR "${CMAKE_CURRENT_SOURCE_DIR}/vstd" CACHE PATH "Path to a vstd checkout")
add_subdirectory("${VSTD_SOURCE_DIR}" vstd EXCLUDE_FROM_ALL)

add_subdirectory(clife)
add_subdirectory(cneuro)
add_subdirectory(cevolution)
