cmake_minimum_required(VERSION 4.5.1)

project("bsod" LANGUAGES CXX)

add_executable("main" "src/main.cpp")

set_target_properties("main" PROPERTIES
    CXX_STANDARD 23
    CXX_STANDARD_REQUIRED ON
    CXX_EXTENSIONS OFF
)