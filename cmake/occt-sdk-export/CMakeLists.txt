cmake_minimum_required(VERSION 3.21)
project(AliceOcctSdkExport LANGUAGES NONE)

if(NOT ALICE_OCCT_CONFIGURATION MATCHES "^(Debug|Release)$"
   OR NOT IS_ABSOLUTE "${ALICE_OCCT_SDK_ROOT}"
   OR NOT IS_ABSOLUTE "${ALICE_OCCT_BIN_FILE}")
    message(FATAL_ERROR "The OCCT export requires a configuration, an SDK prefix and a binary directory receipt.")
endif()

find_package(OpenCASCADE CONFIG REQUIRED COMPONENTS FoundationClasses
             PATHS "${ALICE_OCCT_SDK_ROOT}" "${ALICE_OCCT_SDK_ROOT}/cmake"
             NO_DEFAULT_PATH)
string(TOUPPER "${ALICE_OCCT_CONFIGURATION}" occt_configuration)
get_target_property(kernel_dll TKernel "IMPORTED_LOCATION_${occt_configuration}")
if(NOT IS_ABSOLUTE "${kernel_dll}" OR NOT EXISTS "${kernel_dll}")
    message(FATAL_ERROR "The installed OCCT package has no ${ALICE_OCCT_CONFIGURATION} TKernel DLL for export.")
endif()

file(REAL_PATH "${ALICE_OCCT_SDK_ROOT}" sdk_prefix)
file(REAL_PATH "${kernel_dll}" kernel_dll)
cmake_path(IS_PREFIX sdk_prefix "${kernel_dll}" NORMALIZE is_in_sdk)
get_filename_component(kernel_name "${kernel_dll}" NAME)
string(TOLOWER "${kernel_name}" kernel_name)
if(NOT is_in_sdk OR NOT kernel_name STREQUAL "tkernel.dll")
    message(FATAL_ERROR "The configured TKernel DLL must be part of the selected OCCT SDK.")
endif()

get_filename_component(kernel_bin "${kernel_dll}" DIRECTORY)
file(WRITE "${ALICE_OCCT_BIN_FILE}" "${kernel_bin}\n")
