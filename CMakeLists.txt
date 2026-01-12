cmake_minimum_required(VERSION 3.16)
project(deterministic_memory_allocators LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

add_library(
  dma
  fixed_allocator.cpp
)

target_include_directories(dma PUBLIC include)

target_compile_options(dma PRIVATE
  -Wall -Wextra -Wpedantic
  -fno-exceptions
  -fno-rtti
)