cmake_minimum_required(VERSION 3.20)

project(MyProject LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

add_executable(MyProject
    main.cpp
    Game.cpp
    Level.cpp
)

target_include_directories(MyProject PRIVATE
    ${CMAKE_SOURCE_DIR}
)

if (WIN32)
    target_compile_definitions(MyProject PRIVATE _CRT_SECURE_NO_WARNINGS)
endif()