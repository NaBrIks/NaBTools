# SPDX-License-Identifier: MIT
# Copyright (c) 2026 Oleg Kozhevnikov
cmake_minimum_required(VERSION 3.16)
set(NABTOOLS_NAWSERVER_DIR "$ENV{NABTOOLS_NAWSERVER_DIR}")
if(NOT NABTOOLS_NAWSERVER_DIR)
  set(NABTOOLS_NAWSERVER_DIR "${CMAKE_CURRENT_LIST_DIR}/../../../NaWServer")
endif()
set(EXTRA_COMPONENT_DIRS "${CMAKE_CURRENT_LIST_DIR}/../.." "${NABTOOLS_NAWSERVER_DIR}")
set(NAWFSTORE_MAX_PROFILES 5)
set(NAWFSTORE_WITH_CONSOLE OFF)
set(NAWFSTORE_WITH_SOFTAP OFF)
option(NABTOOLS_LCD7 "Build the Waveshare S3 800x480 research screen" OFF)
if(NABTOOLS_LCD7)
  list(APPEND EXTRA_COMPONENT_DIRS "${CMAKE_CURRENT_LIST_DIR}/display/research_lcd7")
endif()
include($ENV{IDF_PATH}/tools/cmake/project.cmake)
# ESP-IDF 5.5 and 6.1 use different lock formats. Each build gets its own lock.
idf_build_set_property(DEPENDENCIES_LOCK "${CMAKE_BINARY_DIR}/dependencies.lock")
project(nabtools_research)
