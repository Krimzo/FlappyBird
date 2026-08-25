cmake_minimum_required(VERSION 4.4.0)
project(FlappyBird LANGUAGES C CXX)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

file(GLOB_RECURSE flappy_bird_sources CONFIGURE_DEPENDS source/*.cpp)
add_executable(flappy_bird ${flappy_bird_sources})
target_include_directories(flappy_bird PUBLIC source)
set_target_properties(flappy_bird PROPERTIES
    DEBUGGER_WORKING_DIRECTORY ${CMAKE_SOURCE_DIR})
