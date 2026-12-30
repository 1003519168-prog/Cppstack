cmake_minimum_required(VERSION 3.16)

if(NOT DEFINED APP_TARGET OR APP_TARGET STREQUAL "")
    message(FATAL_ERROR "APP_TARGET is not set. Pass -DAPP_TARGET=<name> from build.yml.")
endif()

if(NOT DEFINED APP_VERSION OR APP_VERSION STREQUAL "")
    set(APP_VERSION "0.1.0")
endif()

project(${APP_TARGET} VERSION ${APP_VERSION} LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

include(FetchContent)

FetchContent_Declare(
    imgui
    GIT_REPOSITORY https://github.com/ocornut/imgui.git
    GIT_TAG v1.91.0
)
FetchContent_MakeAvailable(imgui)

if(NOT DEFINED FILAMENT_DIR)
    set(FILAMENT_DIR "${CMAKE_SOURCE_DIR}/external/filament")
endif()

include_directories(
    ${FILAMENT_DIR}/include
    ${imgui_SOURCE_DIR}
    ${imgui_SOURCE_DIR}/backends
)

set(IMGUI_SOURCES
    ${imgui_SOURCE_DIR}/imgui.cpp
    ${imgui_SOURCE_DIR}/imgui_draw.cpp
    ${imgui_SOURCE_DIR}/imgui_tables.cpp
    ${imgui_SOURCE_DIR}/imgui_widgets.cpp
    ${imgui_SOURCE_DIR}/backends/imgui_impl_sdl2.cpp
    ${imgui_SOURCE_DIR}/backends/imgui_impl_opengl3.cpp
)

if(ANDROID)
    add_library(${APP_TARGET} SHARED src/main.cpp ${IMGUI_SOURCES})
    link_directories(${FILAMENT_DIR}/lib/arm64-v8a)
    target_link_libraries(${APP_TARGET} PRIVATE
        filament backend utils math filabridge filaflat
        android log EGL GLESv3
    )
elseif(WIN32)
    find_package(SDL2 CONFIG REQUIRED)
    find_package(SDL2_mixer CONFIG REQUIRED)
    add_executable(${APP_TARGET} src/main.cpp ${IMGUI_SOURCES} windows/app.manifest)
    target_link_directories(${APP_TARGET} PRIVATE ${FILAMENT_DIR}/lib/x86_64/mt)
    target_link_libraries(${APP_TARGET} PRIVATE
        filament backend bluegl bluevk utils math filabridge filaflat
        SDL2::SDL2 SDL2::SDL2main SDL2_mixer::SDL2_mixer
        opengl32 gdi32 user32 shell32
    )
else()
    find_package(SDL2 REQUIRED)
    find_package(PkgConfig REQUIRED)
    pkg_check_modules(SDL2_MIXER REQUIRED SDL2_mixer)
    include_directories(${SDL2_INCLUDE_DIRS} ${SDL2_MIXER_INCLUDE_DIRS})
    link_directories(${FILAMENT_DIR}/lib/x86_64)
    add_executable(${APP_TARGET} src/main.cpp ${IMGUI_SOURCES})
    target_link_libraries(${APP_TARGET} PRIVATE
        filament backend bluegl bluevk utils math filabridge filaflat
        ${SDL2_LIBRARIES} ${SDL2_MIXER_LIBRARIES}
        GL pthread dl
    )
endif()
