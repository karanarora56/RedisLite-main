cmake_minimum_required(VERSION 3.20)

project(RedisLite LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

find_package(Threads REQUIRED)

add_executable(redis-lite-server src/main.cpp)
target_include_directories(redis-lite-server PRIVATE src)
target_link_libraries(redis-lite-server PRIVATE Threads::Threads)

add_executable(redis-lite-cli client/cli.cpp)
target_link_libraries(redis-lite-cli PRIVATE Threads::Threads)

if(WIN32)
    target_link_libraries(redis-lite-server PRIVATE ws2_32)
    target_link_libraries(redis-lite-cli PRIVATE ws2_32)
endif()

option(REDISLITE_BUILD_TESTS "Build the GoogleTest test suite" OFF)

if(REDISLITE_BUILD_TESTS)
    enable_testing()
    find_package(GTest CONFIG REQUIRED)

    set(REDISLITE_TESTS
        test_cache
        test_eviction
        test_expiry
        test_persistence
        test_protocol
        test_server
        test_shard
    )

    foreach(test_name IN LISTS REDISLITE_TESTS)
        add_executable(${test_name} tests/${test_name}.cpp)
        target_include_directories(${test_name} PRIVATE src tests)
        target_link_libraries(${test_name} PRIVATE GTest::gtest_main Threads::Threads)
        add_test(NAME ${test_name} COMMAND ${test_name})
    endforeach()

    if(WIN32)
        target_link_libraries(test_server PRIVATE ws2_32)
    endif()
endif()
