add_library(ComputerPlayer)
add_library(ComputerPlayer::ComputerPlayer ALIAS ComputerPlayer)

target_sources(ComputerPlayer
    PRIVATE
        ComputerPlayer.cpp
        TicTacToeEvaluator.cpp
    PUBLIC
        FILE_SET HEADERS
        BASE_DIRS ${PROJECT_SOURCE_DIR}
        FILES
            ComputerPlayer.h
            TicTacToeEvaluator.h
)

target_include_directories(ComputerPlayer
    PRIVATE
        ${CMAKE_CURRENT_SOURCE_DIR}
)

target_link_libraries(ComputerPlayer
    PUBLIC
        Components::Components
        GamePlayer::GamePlayer
        TicTacToeState::TicTacToeState
    PRIVATE
        TicTacToe::BuildOptions
)

set_target_properties(ComputerPlayer PROPERTIES DEBUG_POSTFIX d)

if(${PROJECT_NAME}_BUILD_TESTS)
    add_subdirectory(test)
endif()
