# Specify the minimum version for CMake

cmake_minimum_required(VERSION 3.22)

# Project's name
project(mmmulti)

include(FetchContent)

# We build using c++17
set(CMAKE_CXX_STANDARD 17)

set(THREADS_PREFER_PTHREAD_FLAG ON)
find_package(OpenMP REQUIRED)
find_package(Threads REQUIRED)

# Use all standard-compliant optimizations
set (CMAKE_C_FLAGS "${CMAKE_C_FLAGS} -O3 -g")
set (CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -O3 -g")
# for debugging, unset and run with ASAN_OPTIONS=detect_leaks=1:symbolize=1 LSAN_OPTIONS=verbosity=1:log_threads=1
#set (CMAKE_C_FLAGS "${CMAKE_C_FLAGS} -O -g -fsanitize=address")
#set (CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -O -g -fsanitize=address")
# arm64 doesn't support mcx16 flag
if(CMAKE_SYSTEM_PROCESSOR MATCHES "x86_64|AMD64|i686")
  add_compile_options(-mcx16)
endif()

# Set the output folder where your program will be created
set(CMAKE_BINARY_DIR ${CMAKE_SOURCE_DIR}/bin)
set(EXECUTABLE_OUTPUT_PATH ${CMAKE_BINARY_DIR})
set(LIBRARY_OUTPUT_PATH ${CMAKE_SOURCE_DIR}/lib)

# The following folder will be included
include_directories("${PROJECT_SOURCE_DIR}")

# Add external projects
include(${CMAKE_ROOT}/Modules/ExternalProject.cmake)

# TODO: We're using INSTALL_DIR very wrong. We *should* be actually installing
# the external projects into their prefixes and working with the installed
# files. Instead we're building but not installing them and trying to work with
# the non-installed build trees.
# 
# Hence the blanked out INSTALL_COMMANDs to suppress the install step.
#
# We need to NOT blank out UPDATE_COMMAND or we can never change the Git revision we point to.
# The cost of this is that we have to re-configure on every build if we do update.

# sdsl-lite (full build using its cmake config)
FetchContent_Declare(sdsl-lite
    GIT_REPOSITORY https://github.com/vgteam/sdsl-lite.git
    GIT_TAG        vg-cmake-hublabel
    EXCLUDE_FROM_ALL
)

set(BUILD_SHARED_LIBS OFF CACHE BOOL "Do not build a shared library for libdivsufsort")
set(BUILD_EXAMPLES OFF CACHE BOOL "Do not build libdivsufsort example")
set(BUILD_DIVSUFSORT64 ON CACHE BOOL "Build libdivsufsort in 64-bits mode")
FetchContent_Declare(libdivsufsort
    GIT_REPOSITORY https://github.com/vgteam/libdivsufsort.git
    GIT_TAG        5ad79590572480e6d480703db99f070739f06961
    EXCLUDE_FROM_ALL
)

# DYNAMIC (full build using its cmake config)
FetchContent_Declare(dynamic
    GIT_REPOSITORY https://github.com/vgteam/DYNAMIC.git
    GIT_TAG        095dc9dba0e9a775cbf2cea1cefc0896ce3217a2
    EXCLUDE_FROM_ALL
)

FetchContent_Declare(hopscotch_map
    GIT_REPOSITORY https://github.com/Tessil/hopscotch-map.git
    GIT_TAG        2bdc14c19e2fdfd000dc8649fa1b60f9d2810ce7
    EXCLUDE_FROM_ALL
)

# atomic queue
FetchContent_Declare(atomic_queue
    GIT_REPOSITORY https://github.com/max0x7ba/atomic_queue.git
    GIT_TAG        f68d9800936d15484c05d583c74060fb3811d8f8
    EXCLUDE_FROM_ALL
)

# paryfor parallel_for
set(CMAKE_POLICY_VERSION_MINIMUM 3.5)
FetchContent_Declare(paryfor
    GIT_REPOSITORY https://github.com/electricEpilith/paryfor.git
    GIT_TAG        0a62fee64d632119ae8b901ef707e91062afcc1f
    EXCLUDE_FROM_ALL
)

# In-place Parallel Super Scalar Samplesort (IPS⁴o), header only
FetchContent_Declare(ips4o
    GIT_REPOSITORY https://github.com/electricEpilith/ips4o.git
    GIT_TAG        2af2fd6899e04fe9158d65ee6247be92df45be7d
    EXCLUDE_FROM_ALL
)

FetchContent_Declare(mio
    GIT_REPOSITORY https://github.com/vimpunk/mio.git
    GIT_TAG        8b6b7d878c89e81614d05edca7936de41ccdd2da
    EXCLUDE_FROM_ALL
)

FetchContent_MakeAvailable(
  sdsl-lite
  libdivsufsort
  dynamic
  hopscotch_map
  atomic_queue
  paryfor
  ips4o
  mio
)

# taywee's C++ args library, header only
set(tayweeargs_INCLUDE deps/args)

#set(CMAKE_BUILD_TYPE Release)

# set up our target executable and specify its dependencies and includes
add_executable(mmmulti
  src/main.cpp
)

target_include_directories(mmmulti PUBLIC
  "src"
  "${tayweeargs_INCLUDE}"
)

# mmmulti library
add_library(mmmulti_lib STATIC
  src/main.cpp
)
target_include_directories(mmmulti_lib PUBLIC
  src
  ${tayweeargs_INCLUDE}
)

#needed for ips4o (needs to be PUBLIC)
target_link_libraries(mmmulti_lib PUBLIC OpenMP::OpenMP_CXX)

target_link_libraries(mmmulti_lib PRIVATE
  paryfor
  sdsl
  divsufsort divsufsort64
  dynamic
  tsl::hopscotch_map 
  atomic_queue
  Threads::Threads
  ips4o
  mio-headers
  mio
)
  

target_link_libraries(mmmulti PRIVATE
  paryfor
  sdsl
  divsufsort divsufsort64
  dynamic
  tsl::hopscotch_map 
  atomic_queue
  Threads::Threads
  OpenMP::OpenMP_CXX
  ips4o
  mio-headers
  mio
)




if (APPLE)
elseif (TRUE)
  # this was hard to track down
  # https://stackoverflow.com/questions/35116327/when-g-static-link-pthread-cause-segmentation-fault-why
  #set(CMAKE_EXE_LINKER_FLAGS "-static -Wl,--whole-archive -lpthread -Wl,--no-whole-archive")
endif()



