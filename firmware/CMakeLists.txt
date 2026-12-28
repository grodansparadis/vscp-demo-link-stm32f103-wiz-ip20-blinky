cmake_minimum_required(VERSION 3.22)

#
# This file is generated only once,
# and is not re-generated if converter is called multiple times.
#
# User is free to modify the file as much as necessary
#

# Setup compiler settings
set(CMAKE_C_STANDARD 11)
set(CMAKE_C_STANDARD_REQUIRED ON)
set(CMAKE_C_EXTENSIONS ON)


# Define the build type
if(NOT CMAKE_BUILD_TYPE)
    set(CMAKE_BUILD_TYPE "Debug")
endif()

# Set the project name
set(CMAKE_PROJECT_NAME firmware)

# Enable compile command to ease indexing with e.g. clangd
set(CMAKE_EXPORT_COMPILE_COMMANDS TRUE)

# Core project settings
project(${CMAKE_PROJECT_NAME})
message("Build type: " ${CMAKE_BUILD_TYPE})

# Enable CMake support for ASM and C languages
enable_language(C ASM)

# Create an executable object type
add_executable(${CMAKE_PROJECT_NAME})

# The VSCP firmware library, fetched at a pinned commit
include(FetchContent)
set(VSCP_FIRMWARE_GIT_TAG "8bc7c264152370f7be8c839950e34fd06235cc32"
    CACHE STRING "vscp-firmware git tag/branch/commit to fetch")
FetchContent_Declare(
    vscp_firmware
    GIT_REPOSITORY https://github.com/grodansparadis/vscp-firmware.git
    GIT_TAG        ${VSCP_FIRMWARE_GIT_TAG}
    # Only the sources are used; don't add_subdirectory() it.
    SOURCE_SUBDIR  _no_cmake_
)
FetchContent_MakeAvailable(vscp_firmware)
set(VSCP_FIRMWARE_DIR "${vscp_firmware_SOURCE_DIR}/src")

# Add STM32CubeMX generated sources
add_subdirectory(cmake/stm32cubemx)

# Link directories setup
target_link_directories(${CMAKE_PROJECT_NAME} PRIVATE
    # Add user defined library search paths
)

# Add sources to executable
target_sources(${CMAKE_PROJECT_NAME} PRIVATE
    # Add user sources here
    ${CMAKE_CURRENT_SOURCE_DIR}/Core/Src/flash_storage.c
    ${CMAKE_CURRENT_SOURCE_DIR}/Core/Src/libc_shim.c
    ${CMAKE_CURRENT_SOURCE_DIR}/callbacks-link.c
    ${CMAKE_CURRENT_SOURCE_DIR}/callbacks-vscp-protocol.c
    ${VSCP_FIRMWARE_DIR}/vscp-fifo.c
#    ${VSCP_FIRMWARE_DIR}/vscp-aes.c
#    ${VSCP_FIRMWARE_DIR}/vscp-crc.c
    ${VSCP_FIRMWARE_DIR}/vscp-firmware-helper.c
    ${VSCP_FIRMWARE_DIR}/vscp-link-protocol.c
    ${VSCP_FIRMWARE_DIR}/vscp-firmware-level2.c
#    ${VSCP_FIRMWARE_DIR}/vscp-binary-protocol.c
)

# Add include paths
target_include_directories(${CMAKE_PROJECT_NAME} PRIVATE
    # Add user defined include paths
    ${CMAKE_CURRENT_SOURCE_DIR}/
    ${VSCP_FIRMWARE_DIR}/
)

# Add project symbols (macros)
target_compile_definitions(${CMAKE_PROJECT_NAME} PRIVATE
    # Add user defined symbols
)

# Remove wrong libob.a library dependency when using cpp files
list(REMOVE_ITEM CMAKE_C_IMPLICIT_LINK_LIBRARIES ob)

# Add linked libraries
target_link_libraries(${CMAKE_PROJECT_NAME}
    stm32cubemx

    # Add user defined libraries
)

# Optimize for size and enable LTO for non-Debug builds
if(NOT CMAKE_BUILD_TYPE STREQUAL "Debug")
    target_compile_options(${CMAKE_PROJECT_NAME} PRIVATE -Os -flto -ffunction-sections -fdata-sections )
    target_link_options(${CMAKE_PROJECT_NAME} PRIVATE -Wl,--gc-sections -flto)
else()
    target_compile_options(${CMAKE_PROJECT_NAME} PRIVATE -Os -flto -ffunction-sections -fdata-sections)
    target_link_options(${CMAKE_PROJECT_NAME} PRIVATE -Wl,--gc-sections -flto)
endif()

# Post-build: generate .hex and .bin from .elf
add_custom_command(TARGET ${CMAKE_PROJECT_NAME} POST_BUILD
    COMMAND ${CMAKE_OBJCOPY} -O ihex   $<TARGET_FILE:${CMAKE_PROJECT_NAME}> $<TARGET_FILE_DIR:${CMAKE_PROJECT_NAME}>/${CMAKE_PROJECT_NAME}.hex
    COMMAND ${CMAKE_OBJCOPY} -O binary $<TARGET_FILE:${CMAKE_PROJECT_NAME}> $<TARGET_FILE_DIR:${CMAKE_PROJECT_NAME}>/${CMAKE_PROJECT_NAME}.bin
    COMMENT "Generating HEX and BIN from ELF"
)
