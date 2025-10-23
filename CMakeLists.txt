cmake_minimum_required(VERSION 3.30.2)

# https://cmake.org/cmake/help/latest/module/FetchContent.html
set(CMAKE_CXX_STANDARD 23)

include(FetchContent)

FetchContent_Declare(
        twist
        GIT_REPOSITORY https://gitlab.com/ricnorr/twist.git
        GIT_TAG kek
)
FetchContent_MakeAvailable(twist)

add_executable(my_test main.cpp)
target_link_libraries(my_test PRIVATE twist)