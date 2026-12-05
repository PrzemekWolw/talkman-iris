cmake_minimum_required(VERSION 3.16)
project(talkmaniris_engine LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)
if(NOT CMAKE_BUILD_TYPE)
  set(CMAKE_BUILD_TYPE Release)
endif()

set(IRIS_WARNINGS -Wall -Wextra -Wshadow -Wconversion -Wno-sign-conversion)

set(IRIS_SOURCES
  src/image.cpp
  src/segment.cpp
  src/encode.cpp
  src/iris_api.cpp)

add_library(talkmaniris_engine_static STATIC ${IRIS_SOURCES})
target_include_directories(talkmaniris_engine_static PUBLIC include PRIVATE src)
target_compile_options(talkmaniris_engine_static PRIVATE ${IRIS_WARNINGS})
set_target_properties(talkmaniris_engine_static PROPERTIES POSITION_INDEPENDENT_CODE ON)

add_library(talkmaniris_engine SHARED ${IRIS_SOURCES})
target_include_directories(talkmaniris_engine PUBLIC include PRIVATE src)
target_compile_options(talkmaniris_engine PRIVATE ${IRIS_WARNINGS} -fvisibility=hidden -fvisibility-inlines-hidden)
if(NOT APPLE)
  target_link_options(talkmaniris_engine PRIVATE "-Wl,--version-script=${CMAKE_CURRENT_SOURCE_DIR}/libtalkmaniris_engine.map.txt")
endif()

add_executable(iris_unit_tests tests/unit_tests.cpp)
target_include_directories(iris_unit_tests PRIVATE src)
target_compile_options(iris_unit_tests PRIVATE ${IRIS_WARNINGS})
target_link_libraries(iris_unit_tests PRIVATE talkmaniris_engine_static)
find_package(Threads REQUIRED)
target_link_libraries(iris_unit_tests PRIVATE Threads::Threads)

add_executable(iris_cli tools/iris_cli.cpp)
target_include_directories(iris_cli PRIVATE src)
target_compile_options(iris_cli PRIVATE ${IRIS_WARNINGS})
target_link_libraries(iris_cli PRIVATE talkmaniris_engine_static)

enable_testing()
add_test(NAME unit COMMAND iris_unit_tests)
