cmake_minimum_required(VERSION 3.22)
project(move-transition VERSION 3.2.2 LANGUAGES C)

find_package(OBSAndroidPlugin REQUIRED)

set(UPSTREAM_DIR "${CMAKE_CURRENT_SOURCE_DIR}/src" CACHE PATH "Path to exeldro/obs-move-transition checkout")
if(NOT EXISTS "${UPSTREAM_DIR}/move-transition.c")
  message(FATAL_ERROR "Upstream source not found at UPSTREAM_DIR='${UPSTREAM_DIR}'. Clone https://github.com/exeldro/obs-move-transition.git (commit dcb4333) or pass -DUPSTREAM_DIR=...")
endif()

configure_file("${UPSTREAM_DIR}/version.h.in" "${CMAKE_CURRENT_BINARY_DIR}/version.h")

add_library(move-transition MODULE
  "${UPSTREAM_DIR}/move-transition.c"
  "${UPSTREAM_DIR}/move-transition-override-filter.c"
  "${UPSTREAM_DIR}/move-filter.c"
  "${UPSTREAM_DIR}/move-source-filter.c"
  "${UPSTREAM_DIR}/move-source-swap-filter.c"
  "${UPSTREAM_DIR}/move-value-filter.c"
  "${UPSTREAM_DIR}/move-action-filter.c"
  "${UPSTREAM_DIR}/audio-move.c"
  "${UPSTREAM_DIR}/easing.c"
  "${CMAKE_CURRENT_SOURCE_DIR}/android_plugin_abi.c"
)

target_include_directories(move-transition PRIVATE "${CMAKE_CURRENT_BINARY_DIR}" "${UPSTREAM_DIR}")
target_link_libraries(move-transition PRIVATE OBS::libobs OBS::frontend-api m)
obs_android_configure_plugin(move-transition)
