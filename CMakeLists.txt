cmake_minimum_required(VERSION 3.5.0...3.31.2)

string(TIMESTAMP PROJECT_TIMESTAMP "%Y.%m.%d.%H%M" UTC)
project(DamageMeter VERSION ${PROJECT_TIMESTAMP} LANGUAGES C CXX)

file(REMOVE_RECURSE ${CMAKE_CURRENT_SOURCE_DIR}/src/thirdparty/imgui/)
file(GLOB_RECURSE SRCs
    ${CMAKE_CURRENT_SOURCE_DIR}/src/*.[hc]pp
    ${CMAKE_CURRENT_SOURCE_DIR}/src/GW2RE/Util/*.cpp
    ${CMAKE_CURRENT_SOURCE_DIR}/src/GW2RE/Game/Agent/Agent.cpp
    ${CMAKE_CURRENT_SOURCE_DIR}/src/GW2RE/Game/Gadget/Gadget.cpp
    ${CMAKE_CURRENT_SOURCE_DIR}/src/GW2RE/Game/Gadget/GdAttackTarget.cpp
    ${CMAKE_CURRENT_SOURCE_DIR}/src/GW2RE/Game/Player/Player.cpp
    ${CMAKE_CURRENT_SOURCE_DIR}/src/GW2RE/Game/Game/EventApi.cpp
    ${CMAKE_CURRENT_SOURCE_DIR}/src/GW2RE/Game/PropContext.cpp
    ${CMAKE_CURRENT_SOURCE_DIR}/src/GW2RE/Game/Char/ChCliContext.cpp
    ${CMAKE_CURRENT_SOURCE_DIR}/src/GW2RE/Game/Char/Character.cpp
    ${CMAKE_CURRENT_SOURCE_DIR}/src/GW2RE/Game/Combat/Tracker/CombatEvent.cpp
    ${CMAKE_CURRENT_SOURCE_DIR}/src/GW2RE/Game/Combat/Tracker/CombatTracker.cpp
    ${CMAKE_CURRENT_SOURCE_DIR}/src/GW2RE/Game/VdfContext.cpp
    ${CMAKE_CURRENT_SOURCE_DIR}/src/GW2RE/Game/Frame/Frame.cpp
    ${CMAKE_CURRENT_SOURCE_DIR}/src/GW2RE/Game/Frame/FrameApi.cpp
    ${CMAKE_CURRENT_SOURCE_DIR}/src/GW2RE/Game/Types.cpp
)
find_package(imgui REQUIRED)
add_library(${PROJECT_NAME}
    SHARED
        ${SRCs}
)

string(REGEX REPLACE "^0" "" CROPPED_PROJECT_VERSION_TWEAK "${PROJECT_VERSION_TWEAK}")
file(WRITE ${CMAKE_BINARY_DIR}/include/Version.h "
// Auto-generated header. Do not edit manually.
#pragma once
#define V_MAJOR ${PROJECT_VERSION_MAJOR}
#define V_MINOR ${PROJECT_VERSION_MINOR}
#define V_BUILD ${PROJECT_VERSION_PATCH}
#define V_REVISION ${CROPPED_PROJECT_VERSION_TWEAK}
")
find_package(Git)
execute_process(
    COMMAND
        ${GIT_EXECUTABLE} config --get remote.origin.url
    WORKING_DIRECTORY
        ${CMAKE_CURRENT_SOURCE_DIR}
    OUTPUT_VARIABLE GIT_REMOTE_URL
    OUTPUT_STRIP_TRAILING_WHITESPACE
    COMMAND_ERROR_IS_FATAL ANY
)
string(REGEX REPLACE "^git@github.com:" "https://github.com/" GIT_REMOTE_URL_HTTPS "${GIT_REMOTE_URL}")
file(WRITE ${CMAKE_BINARY_DIR}/include/Remote.h "// Auto-generated header. Do not edit manually.
#pragma once
#define REMOTE_URL \"${GIT_REMOTE_URL_HTTPS}\"
")
file(WRITE ${CMAKE_BINARY_DIR}/include/imgui/imgui.h "// Auto-generated header. Do not edit manually.
#pragma once
#include <imgui.h>
")
file(WRITE ${CMAKE_BINARY_DIR}/include/imgui/imgui_internal.h "// Auto-generated header. Do not edit manually.
#pragma once
#include <imgui_internal.h>
")
target_include_directories(${PROJECT_NAME}
    PRIVATE
        ${CMAKE_CURRENT_SOURCE_DIR}/src
        ${CMAKE_CURRENT_SOURCE_DIR}/src/thirdparty
        ${CMAKE_CURRENT_SOURCE_DIR}/src/GW2RE
        ${CMAKE_BINARY_DIR}/include
)
target_link_libraries(${PROJECT_NAME}
    imgui::imgui
)
set_target_properties(${PROJECT_NAME} PROPERTIES OUTPUT_NAME "Personal_Combat_Metrics")
install(TARGETS ${PROJECT_NAME}
    RUNTIME DESTINATION "."
)
