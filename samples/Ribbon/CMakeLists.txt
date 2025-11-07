cmake_minimum_required(VERSION 3.16)
project(Ribbon LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

# Allow the user to point to the Win32xx root (where wxx_*.h live).
set(WIN32XX_ROOT "${CMAKE_SOURCE_DIR}/../.." CACHE PATH "Path to Win32xx root (contains wxx_*.h)")

find_path(WIN32XX_INCLUDE
  NAMES wxx_appcore.h
  PATHS ${WIN32XX_ROOT} ${WIN32XX_ROOT}/include ${WIN32XX_ROOT}/Include
  NO_DEFAULT_PATH)

if (WIN32XX_INCLUDE)
  message(STATUS "Found Win32xx include: ${WIN32XX_INCLUDE}")
else()
  message(WARNING "Could not find wxx_appcore.h. Set WIN32XX_ROOT cache to the Win32xx root if needed.")
endif()

include_directories(${WIN32XX_INCLUDE} "${CMAKE_SOURCE_DIR}/src")

# Collect sources
file(GLOB SRC_FILES
  "${CMAKE_SOURCE_DIR}/src/*.cpp"
)

set(RC_FILES
  "${CMAKE_SOURCE_DIR}/src/Resource.rc"
)

set(OTHER_FILES
  "${CMAKE_SOURCE_DIR}/src/Ribbon.bml"
  "${CMAKE_SOURCE_DIR}/src/Ribbon.xml"
)

add_executable(Ribbon WIN32 ${SRC_FILES} ${RC_FILES} ${OTHER_FILES})

# Precompiled header (CMake 3.16+)
target_precompile_headers(Ribbon PRIVATE "${CMAKE_SOURCE_DIR}/src/stdafx.h")

target_include_directories(Ribbon PRIVATE "${CMAKE_SOURCE_DIR}/src")

# Link common Windows libs used by Ribbon samples
target_link_libraries(Ribbon PRIVATE
  comctl32
  ole32
  oleaut32
  uuid
  shlwapi
)

# Ensure the project is built as Unicode (matches the original VS projects)
target_compile_definitions(Ribbon PRIVATE
  UNICODE
  _UNICODE
  # NOMINMAX
  # "_WIN32_WINNT=0x0601"
  # "WINVER=0x0601"
)

# The project's resources (Resource.rc) already contain a manifest (RT_MANIFEST).
# Disable the linker's automatic manifest generation to avoid duplicate MANIFEST resources
# and disable incremental linking which is a common cause of LNK1123 in some VS/toolset combinations.
if(MSVC)
  target_link_options(Ribbon PRIVATE "/MANIFEST:NO" "/INCREMENTAL:NO")
endif()

# # Ensure Ribbon data files are copied to the output directory
# add_custom_command(TARGET Ribbon POST_BUILD
#   COMMAND ${CMAKE_COMMAND} -E copy_if_different
#     "${CMAKE_SOURCE_DIR}/src/Ribbon.bml"
#     "$<TARGET_FILE_DIR:Ribbon>/Ribbon.bml"
#   COMMAND ${CMAKE_COMMAND} -E copy_if_different
#     "${CMAKE_SOURCE_DIR}/src/Ribbon.xml"
#     "$<TARGET_FILE_DIR:Ribbon>/Ribbon.xml"
# )

# # Helpful output
# message(STATUS "Sources: ${SRC_FILES}")
# message(STATUS "RC files: ${RC_FILES}")
