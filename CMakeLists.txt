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
set(CMAKE_PROJECT_NAME application)

# Enable compile command to ease indexing with e.g. clangd
set(CMAKE_EXPORT_COMPILE_COMMANDS TRUE)

# Core project settings
project(${CMAKE_PROJECT_NAME})
message("Build type: " ${CMAKE_BUILD_TYPE})

# Enable CMake support for ASM and C languages
enable_language(C ASM)

# Create an executable object type
add_executable(${CMAKE_PROJECT_NAME})

# Add STM32CubeMX generated sources
add_subdirectory(cmake/stm32cubemx)

# Link directories setup
target_link_directories(${CMAKE_PROJECT_NAME} PRIVATE
    # Add user defined library search paths
)

# Add sources to executable
target_sources(${CMAKE_PROJECT_NAME} PRIVATE
    # Add user sources here
    Core/Src/log/log.c
    Core/Src/log/SEGGER_RTT.c
)

# Add include paths
target_include_directories(${CMAKE_PROJECT_NAME} PRIVATE
    # Add user defined include paths
    Core/Inc/log
)

# Add project symbols (macros)
target_compile_definitions(${CMAKE_PROJECT_NAME} PRIVATE
    # Add user defined symbols
)

if(DEFINED FW_VERSION)
    target_compile_definitions(${CMAKE_PROJECT_NAME} PRIVATE
        FW_VERSION="${FW_VERSION}"
    )
endif()

set(APP_FLASH_LENGTH 0x2800)

function(configure_app_slot target_name output_name flash_origin)
    set_target_properties(${target_name} PROPERTIES
        OUTPUT_NAME ${output_name}
        ADDITIONAL_CLEAN_FILES ${output_name}.map
    )

    target_compile_definitions(${target_name} PRIVATE
        APP_FLASH_ORIGIN=${flash_origin}
        APP_FLASH_LENGTH=${APP_FLASH_LENGTH}
    )

    if(DEFINED FW_VERSION)
        target_compile_definitions(${target_name} PRIVATE
            FW_VERSION="${FW_VERSION}"
        )
    endif()

    target_link_options(${target_name} PRIVATE
        "LINKER:--defsym=APP_FLASH_ORIGIN=${flash_origin}"
        "LINKER:--defsym=APP_FLASH_LENGTH=${APP_FLASH_LENGTH}"
        "SHELL:-Wl,-Map=$<TARGET_FILE_DIR:${target_name}>/$<TARGET_FILE_BASE_NAME:${target_name}>.map"
    )

    add_custom_command(TARGET ${target_name} POST_BUILD
        COMMAND ${CMAKE_OBJCOPY} -O binary
            $<TARGET_FILE:${target_name}>
            $<TARGET_FILE_DIR:${target_name}>/$<TARGET_FILE_BASE_NAME:${target_name}>.bin
        COMMENT "Generating ${output_name}.bin"
    )
endfunction()

# Remove wrong libob.a library dependency when using cpp files
list(REMOVE_ITEM CMAKE_C_IMPLICIT_LINK_LIBRARIES ob)

# Add linked libraries
target_link_libraries(${CMAKE_PROJECT_NAME}
    stm32cubemx

    # Add user defined libraries
)

configure_app_slot(${CMAKE_PROJECT_NAME} application_app1 0x0800A000)

add_executable(application_app2
    Core/Src/main.c
    Core/Src/stm32f1xx_it.c
    Core/Src/stm32f1xx_hal_msp.c
    Core/Src/sysmem.c
    Core/Src/syscalls.c
    startup_stm32f103xb.s
    Core/Src/log/log.c
    Core/Src/log/SEGGER_RTT.c
)

target_include_directories(application_app2 PRIVATE
    Core/Inc/log
)

target_link_libraries(application_app2
    stm32cubemx
    STM32_Drivers
    ${TOOLCHAIN_LINK_LIBRARIES}
)

configure_app_slot(application_app2 application_app2 0x0800C800)
