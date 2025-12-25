cmake_minimum_required(VERSION 3.20)
project(FlappyBird)
find_package(SDL3  REQUIRED)
find_package(SDL3_image REQUIRED) 

add_executable(game game.cpp) 

target_link_libraries(game SDL3::SDL3 SDL3_image::SDL3_image)
target_include_directories(game PRIVATE include)
