cmake_minimum_required(VERSION 3.21.0)
project(cmaketraining VERSION 0.1.0 LANGUAGES C CXX)

add_executable(cmaketraining main.cpp)

include(CTest)
enable_testing()

