# Top-level build script for esp-p4-hosted
# Target: ESP32-P4 (host) + ESP32-C6 (Wi-Fi slave via ESP-Hosted)
cmake_minimum_required(VERSION 3.16)

include($ENV{IDF_PATH}/tools/cmake/project.cmake)

project(esp_p4_hosted)
