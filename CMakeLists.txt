##-----------------------------------------------------------------------------
##
## Copyright (C) 2015-2026 David Hill
##
## See COPYING for license information.
##
##-----------------------------------------------------------------------------
##
## Root CMake file.
##
##-----------------------------------------------------------------------------

cmake_minimum_required(VERSION 3.1...4.5)

project(acsvm)

include(CheckCXXCompilerFlag)


##----------------------------------------------------------------------------|
## Functions                                                                  |
##

##
## ACSVM_INSTALL_EXE
##
function(ACSVM_INSTALL_EXE name)
   if(ACSVM_INSTALL_EXE)
      install(TARGETS ${name}
         RUNTIME DESTINATION bin
         LIBRARY DESTINATION lib
         ARCHIVE DESTINATION lib
      )
   endif()
endfunction()

##
## ACSVM_INSTALL_LIB
##
function(ACSVM_INSTALL_LIB name nameAPI pathAPI)
   if(ACSVM_INSTALL_API)
      install(FILES ${ACSVM_${nameAPI}_H}
         DESTINATION include/ACSVM/${pathAPI})
   endif()

   if(ACSVM_INSTALL_LIB)
      if(ACSVM_INSTALL_API)
         install(TARGETS ${name}
            RUNTIME DESTINATION bin
            LIBRARY DESTINATION lib
            ARCHIVE DESTINATION lib
         )
      elseif(ACSVM_SHARED)
         install(TARGETS ${name}
            RUNTIME DESTINATION bin
            LIBRARY DESTINATION lib
         )
      endif()
   endif()
endfunction()

##
## ACSVM_TARGET_COMMON
##
function(ACSVM_TARGET_COMMON target)
   target_compile_features(${target} PUBLIC cxx_std_11)

   target_include_directories(${target} PRIVATE "..")

   # TODO 2026-12-29: Update include paths in source files instead of this.
   target_include_directories(${target} PRIVATE .)

   if(ACSVM_CXX_FLAG_Wall)
      target_compile_options(${target} PRIVATE -Wall)
   endif()

   if(ACSVM_CXX_FLAG_Wextra)
      target_compile_options(${target} PRIVATE -Wextra)
   endif()
endfunction()


##----------------------------------------------------------------------------|
## Environment Detection                                                      |
##

set(ACSVM_SHARED_DEFAULT ON)

CHECK_CXX_COMPILER_FLAG(-Wall   ACSVM_CXX_FLAG_Wall)
CHECK_CXX_COMPILER_FLAG(-Wextra ACSVM_CXX_FLAG_Wextra)

if(MSVC)
   # Disable shared by default, as the source does not contain the needed
   # declaration annotations to make that work under MSVC.
   set(ACSVM_SHARED_DEFAULT OFF)
endif()


##----------------------------------------------------------------------------|
## Variables                                                                  |
##

##
## ACSVM_ENABLE_EXEC
##
if(NOT DEFINED ACSVM_ENABLE_EXEC)
   if(EXISTS "${CMAKE_SOURCE_DIR}/Exec")
      set(ACSVM_ENABLE_EXEC ON CACHE BOOL "Enable Exec build.")
   else()
      set(ACSVM_ENABLE_EXEC OFF CACHE BOOL "Enable Exec build.")
   endif()
endif()

##
## ACSVM_ENABLE_UTIL
##
if(NOT DEFINED ACSVM_ENABLE_UTIL)
   if(EXISTS "${CMAKE_SOURCE_DIR}/Util")
      set(ACSVM_ENABLE_UTIL ON CACHE BOOL "Enable Util build.")
   else()
      set(ACSVM_ENABLE_UTIL OFF CACHE BOOL "Enable Util build.")
   endif()
endif()

##
## ACSVM_INSTALL_API
##
if(NOT DEFINED ACSVM_INSTALL_API)
   set(ACSVM_INSTALL_API ON CACHE BOOL "Install ACSVM headers.")
endif()

##
## ACSVM_INSTALL_DOC
##
if(NOT DEFINED ACSVM_INSTALL_DOC)
   set(ACSVM_INSTALL_DOC ON CACHE BOOL "Install ACSVM documentation.")
endif()

##
## ACSVM_INSTALL_EXE
##
if(NOT DEFINED ACSVM_INSTALL_EXE)
   set(ACSVM_INSTALL_EXE ON CACHE BOOL "Install ACSVM executables.")
endif()

##
## ACSVM_INSTALL_LIB
##
if(NOT DEFINED ACSVM_INSTALL_LIB)
   set(ACSVM_INSTALL_LIB ON CACHE BOOL "Install ACSVM libraries.")
endif()

##
## ACSVM_SHARED
##
## If true (or equivalent), libraries will be built as SHARED. Otherwise,
## they are built as STATIC.
##
if(NOT DEFINED ACSVM_SHARED)
   set(ACSVM_SHARED ${ACSVM_SHARED_DEFAULT} CACHE BOOL
      "Build libraries as shared objects.")
endif()

##
## ACSVM_SHARED_DECL
##
## Used internally for convenience in add_library commands.
##
if(ACSVM_SHARED)
   set(ACSVM_SHARED_DECL SHARED)
else()
   set(ACSVM_SHARED_DECL STATIC)
endif()


##----------------------------------------------------------------------------|
## Targets                                                                    |
##

add_subdirectory(ACSVM)

if(ACSVM_ENABLE_EXEC)
   add_subdirectory(Exec)
endif()

if(ACSVM_ENABLE_UTIL)
   add_subdirectory(Util)
endif()

## EOF

