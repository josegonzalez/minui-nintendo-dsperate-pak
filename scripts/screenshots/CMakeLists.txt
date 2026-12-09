# The screenshots rule's build (Makefile, `make screenshots`): render-menu.cpp
# and the menu that ships, linked against DSperate's own libraries. Upstream
# is a subdirectory, so its targets carry their PUBLIC definitions (NEON, JIT)
# and libraries (stdc++fs on GCC 8) here as they do to dsperate itself; a
# hand-written link line had to repeat them and drifted when they changed.
cmake_minimum_required(VERSION 3.16)
project(dsperate_screenshots CXX C)

set(DSPERATE_SRC "" CACHE PATH "the patched DSperate checkout")
if(NOT DSPERATE_SRC)
  message(FATAL_ERROR "DSPERATE_SRC is not set")
endif()
add_subdirectory(${DSPERATE_SRC} dsperate EXCLUDE_FROM_ALL)

set(_sdl ${DSPERATE_SRC}/src/frontend/sdl)
add_executable(render-menu ${CMAKE_CURRENT_SOURCE_DIR}/../render-menu.cpp
  ${_sdl}/minui_menu.cpp ${_sdl}/minui_gfx.cpp ${_sdl}/minui_stb.cpp ${_sdl}/menu.cpp ${_sdl}/ui_font.cpp
  ${_sdl}/settings.cpp ${_sdl}/minui_shader.cpp ${_sdl}/minui_resample.cpp)
set_source_files_properties(${_sdl}/minui_stb.cpp PROPERTIES COMPILE_OPTIONS -w)
target_compile_features(render-menu PRIVATE cxx_std_17)
target_include_directories(render-menu PRIVATE ${DSPERATE_SRC}/src)
target_link_libraries(render-menu PRIVATE dsperate_frontend_video dsperate_core dsperate_i18n)
