add_library(TicTacToeState)
add_library(TicTacToeState::TicTacToeState ALIAS TicTacToeState)

target_sources(TicTacToeState
    PRIVATE
        TicTacToeState.cpp
        ZHash.cpp
    PUBLIC
        FILE_SET HEADERS
        BASE_DIRS ${PROJECT_SOURCE_DIR}
        FILES
            TicTacToeState.h
            ZHash.h
)

target_include_directories(TicTacToeState
    PRIVATE
        ${CMAKE_CURRENT_SOURCE_DIR}
)

target_link_libraries(TicTacToeState
    PUBLIC
        Components::Components
        GamePlayer::GamePlayer
    PRIVATE
        TicTacToe::BuildOptions
)

set_target_properties(TicTacToeState PROPERTIES DEBUG_POSTFIX d)

if(${PROJECT_NAME}_BUILD_TESTS)
    add_subdirectory(test)
endif()
