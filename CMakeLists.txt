cmake_minimum_required(VERSION 4.1)
project(ColoringShape LANGUAGES CXX)

set(CMAKE_RUNTIME_OUTPUT_DIRECTORY ${CMAKE_BINARY_DIR})
set(SFML_DIR "C:/SFML-3.0.2/lib/cmake/SFML")
find_package(SFML 3.0 COMPONENTS System Window Graphics Audio REQUIRED)

add_executable(ColoringShape main.cpp)
target_compile_features(ColoringShape PRIVATE cxx_std_17)
target_link_libraries(ColoringShape PRIVATE SFML::System SFML::Window SFML::Graphics SFML::Audio)

set_property(DIRECTORY ${CMAKE_CURRENT_SOURCE_DIR} PROPERTY VS_STARTUP_PROJECT ColoringShape)
