# Tic-Tac-Toe Project

cmake_minimum_required(VERSION 3.28...4.5)
project(Tic-Tac-Toe
    VERSION 1.1.0
    LANGUAGES C CXX # C is necessary for the SDL3 CMake configuration
)

include(CMakeDependentOption)

#########################################################################
# Options                                                               #
#########################################################################

option(BUILD_SHARED_LIBS "Build libraries as shared libraries" OFF)

cmake_dependent_option(${PROJECT_NAME}_BUILD_TESTS
    "Build ${PROJECT_NAME} tests" OFF "PROJECT_IS_TOP_LEVEL" OFF)

if(PROJECT_IS_TOP_LEVEL)
    if(NOT CMAKE_BUILD_TYPE AND NOT CMAKE_CONFIGURATION_TYPES)
        set(CMAKE_BUILD_TYPE "Release" CACHE STRING "Choose the type of build.")
        set_property(CACHE CMAKE_BUILD_TYPE PROPERTY STRINGS "Debug" "Release" "MinSizeRel" "RelWithDebInfo")
    endif()

    # Keep executables and DLLs together so they run from the build tree on Windows
    set(CMAKE_RUNTIME_OUTPUT_DIRECTORY ${PROJECT_BINARY_DIR}/bin)
endif()

#########################################################################
# Dependencies                                                          #
#########################################################################

include(FetchContent)

# Each dependency is used from the system if it is installed. Otherwise it is fetched from GitHub.

FetchContent_Declare(
    nlohmann_json
    GIT_REPOSITORY https://github.com/nlohmann/json.git
    GIT_TAG        v3.12.0
    GIT_SHALLOW    TRUE
    EXCLUDE_FROM_ALL
    SYSTEM
    FIND_PACKAGE_ARGS 3.12.0
)

FetchContent_Declare(
    CLI11
    GIT_REPOSITORY https://github.com/CLIUtils/CLI11.git
    GIT_TAG        v2.7.2
    GIT_SHALLOW    TRUE
    EXCLUDE_FROM_ALL
    SYSTEM
    FIND_PACKAGE_ARGS 2.7.2
)

FetchContent_Declare(
    SDL3
    GIT_REPOSITORY https://github.com/libsdl-org/SDL.git
    GIT_TAG        release-3.4.22
    GIT_SHALLOW    TRUE
    EXCLUDE_FROM_ALL
    SYSTEM
    FIND_PACKAGE_ARGS 3.4.22
)

# GamePlayer needs nlohmann_json, so that is made available first.
FetchContent_Declare(
    GamePlayer
    GIT_REPOSITORY https://github.com/jambolo/GamePlayer.git
    GIT_TAG        v0.1.0
    GIT_SHALLOW    TRUE
    EXCLUDE_FROM_ALL
    SYSTEM
    FIND_PACKAGE_ARGS 0.1.0
)

# Third-party code is not held to this project's warnings-as-errors
block()
    set(CMAKE_COMPILE_WARNING_AS_ERROR OFF)
    set(SDL_TEST_LIBRARY OFF CACHE BOOL "" FORCE)
    FetchContent_MakeAvailable(nlohmann_json CLI11 SDL3 GamePlayer)
endblock()

if(${PROJECT_NAME}_BUILD_TESTS)
    set(gtest_force_shared_crt ON CACHE BOOL "" FORCE)
    set(INSTALL_GTEST OFF CACHE BOOL "" FORCE)
    FetchContent_Declare(
        GoogleTest
        GIT_REPOSITORY https://github.com/google/googletest.git
        GIT_TAG        v1.18.0
        GIT_SHALLOW    TRUE
        EXCLUDE_FROM_ALL
        SYSTEM
        FIND_PACKAGE_ARGS 1.18.0 NAMES GTest
    )
    block()
        set(CMAKE_COMPILE_WARNING_AS_ERROR OFF)
        FetchContent_MakeAvailable(GoogleTest)
    endblock()
endif()

#########################################################################
# Build options shared by every target                                  #
#########################################################################

add_library(TicTacToeBuildOptions INTERFACE)
add_library(TicTacToe::BuildOptions ALIAS TicTacToeBuildOptions)

target_compile_features(TicTacToeBuildOptions INTERFACE cxx_std_17)

target_compile_options(TicTacToeBuildOptions
    INTERFACE
        $<$<CXX_COMPILER_ID:MSVC>:/W4 /permissive->
        $<$<NOT:$<CXX_COMPILER_ID:MSVC>>:-Wall -Wextra -Wpedantic>
)

target_compile_definitions(TicTacToeBuildOptions
    INTERFACE
        $<$<PLATFORM_ID:Windows>:NOMINMAX WIN32_LEAN_AND_MEAN VC_EXTRALEAN UNICODE _UNICODE _CRT_SECURE_NO_WARNINGS>
)

set(CMAKE_CXX_EXTENSIONS OFF)

#########################################################################
# Testing                                                               #
#########################################################################

# Adds a GoogleTest executable named <target>_tests, built from the given sources and linked to <target>.
function(add_unit_tests target)
    cmake_parse_arguments(PARSE_ARGV 1 ARG "" "" "SOURCES")
    add_executable(${target}_tests ${ARG_SOURCES})
    target_link_libraries(${target}_tests
        PRIVATE
            ${target}::${target}
            TicTacToe::BuildOptions
            GTest::gtest_main
    )
    gtest_discover_tests(${target}_tests)
endfunction()

if(${PROJECT_NAME}_BUILD_TESTS)
    enable_testing()
    include(GoogleTest)
endif()

#########################################################################
# Libraries                                                             #
#########################################################################

add_subdirectory(Components)
add_subdirectory(TicTacToeState)
add_subdirectory(ComputerPlayer)

#########################################################################
# Executables                                                           #
#########################################################################

add_executable(tictactoe)

target_sources(tictactoe
    PRIVATE
        Game.cpp
        Game.h
        main.cpp
        Window.cpp
        Window.h
)

target_include_directories(tictactoe
    PRIVATE
        ${CMAKE_CURRENT_SOURCE_DIR}
)

target_link_libraries(tictactoe
    PRIVATE
        TicTacToe::BuildOptions
        Components::Components
        ComputerPlayer::ComputerPlayer
        GamePlayer::GamePlayer
        TicTacToeState::TicTacToeState

        CLI11::CLI11
        nlohmann_json::nlohmann_json
        SDL3::SDL3
)

source_group(TREE ${CMAKE_CURRENT_SOURCE_DIR} FILES Game.cpp Game.h main.cpp Window.cpp Window.h)
