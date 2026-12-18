add_library(Components)
add_library(Components::Components ALIAS Components)

target_sources(Components
    PRIVATE
        Board.cpp
    PUBLIC
        FILE_SET HEADERS
        BASE_DIRS ${PROJECT_SOURCE_DIR}
        FILES
            Board.h
            Player.h
)

target_include_directories(Components
    PRIVATE
        ${CMAKE_CURRENT_SOURCE_DIR}
)

target_link_libraries(Components
    PRIVATE
        TicTacToe::BuildOptions
)

set_target_properties(Components PROPERTIES DEBUG_POSTFIX d)

if(${PROJECT_NAME}_BUILD_TESTS)
    add_subdirectory(test)
endif()
