cmake_minimum_required(VERSION 3.10)

project(ZeroTierOneJNI)

file(GLOB core_src_glob ../node/*.cpp)

set(src_files
    ../osdep/OSUtils.cpp
    jni/com_zerotierone_sdk_Node.cpp
    jni/ZT_jniutils.cpp
    jni/ZT_jnicache.cpp)

set(include_dirs
    ${CMAKE_CURRENT_SOURCE_DIR}/../include/
    ${CMAKE_CURRENT_SOURCE_DIR}/../node/
    ${CMAKE_CURRENT_SOURCE_DIR}/../ext/
    ${CMAKE_CURRENT_SOURCE_DIR}/../ext/prometheus-cpp-lite-1.0/core/include/
    ${CMAKE_CURRENT_SOURCE_DIR}/../ext/prometheus-cpp-lite-1.0/simpleapi/include/)

include_directories(${include_dirs})

add_library(${PROJECT_NAME} SHARED ${src_files} ${core_src_glob})

set(CMAKE_C_FLAGS "${CMAKE_C_FLAGS} -Os -Wall -s -Wno-unused-command-line-argument")
set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -Os -Wall -s -Wno-unused-command-line-argument")

target_link_libraries(${PROJECT_NAME} log)
