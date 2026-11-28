cmake_minimum_required(VERSION 3.10)
project(EngineMath LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

add_library(EngineMath STATIC
    "src/Math3d.cpp"
    "src/Bounds.cpp"
)

target_include_directories(EngineMath PUBLIC
    $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/include>
    $<INSTALL_INTERFACE:include>
)

install(TARGETS EngineMath
    EXPORT EngineMathTargets
    ARCHIVE DESTINATION lib
)

install(DIRECTORY include/
    DESTINATION include
)

install(EXPORT EngineMathTargets
    FILE EngineMathConfig.cmake
    NAMESPACE EngineMath::
    DESTINATION lib/cmake/EngineMath
)