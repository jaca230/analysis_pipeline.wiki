
# Creating a Plugin

A plugin is a shared library that provides new stages and/or data products. It follows the same CMake and ROOT dictionary conventions as the core framework.

---

## Steps to Create a Plugin

### 1. Project Layout

A plugin should have parallel `include/` and `src/` trees. Place `LinkDef.h` in the **include** tree.

```
my_plugin/
├── CMakeLists.txt
├── include/analysis_pipeline/my_plugin/
│   ├── LinkDef.h
│   ├── stages/
│   │   └── my_stage.h
│   └── data_products/
│       └── my_product.h
└── src/analysis_pipeline/my_plugin/
    ├── stages/
    │   └── my_stage.cpp
    └── data_products/
        └── my_product.cpp
```

---

### 2. Boilerplate `CMakeLists.txt`

Use this template as a starting point for your plugin’s `CMakeLists.txt`.
Update the **project name**, **namespace**, and **dependencies** to match your needs.

```cmake
cmake_minimum_required(VERSION 3.14)

project(my_plugin VERSION 0.1 LANGUAGES CXX)

# Namespace (default: analysis_pipeline)
if(NOT DEFINED PROJECT_NAMESPACE)
  set(PROJECT_NAMESPACE analysis_pipeline)
endif()

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_POSITION_INDEPENDENT_CODE ON)

include(GNUInstallDirs)
include(CMakePackageConfigHelpers)
include(${CMAKE_CURRENT_SOURCE_DIR}/cmake/CPM.cmake)

# ---------------- Required Packages ----------------
find_package(ROOT REQUIRED COMPONENTS Core RIO Tree Hist)
find_package(analysis_pipeline_core REQUIRED)
include(${ROOT_USE_FILE})

# Add other dependencies here as needed:
# find_package(TBB REQUIRED)
# find_package(unpacker REQUIRED)

# ---------------- Sources ----------------
file(GLOB_RECURSE SOURCES CONFIGURE_DEPENDS src/*.cpp)

# ---------------- Library Target ----------------
add_library(${PROJECT_NAME} SHARED ${SOURCES})
add_library(${PROJECT_NAMESPACE}::${PROJECT_NAME} ALIAS ${PROJECT_NAME})

target_include_directories(${PROJECT_NAME}
  PUBLIC
    $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/include>
    $<INSTALL_INTERFACE:${CMAKE_INSTALL_INCLUDEDIR}>
)

target_link_libraries(${PROJECT_NAME}
  PUBLIC
    analysis_pipeline::analysis_pipeline_core
    analysis_pipeline::spdlog_header_only
    analysis_pipeline::nlohmann_json_header_only
    ROOT::Core ROOT::RIO ROOT::Tree ROOT::Hist
)

# ---------------- ROOT Dictionary ----------------
set(PLUGIN_ROOT_PATH "${CMAKE_CURRENT_SOURCE_DIR}/include/analysis_pipeline/my_plugin")
set(ROOT_LINKDEF ${PLUGIN_ROOT_PATH}/LinkDef.h)

file(GLOB_RECURSE STAGE_HEADERS CONFIGURE_DEPENDS
  ${PLUGIN_ROOT_PATH}/stages/*.h
)
file(GLOB_RECURSE DATAPRODUCT_HEADERS CONFIGURE_DEPENDS
  ${PLUGIN_ROOT_PATH}/data_products/*.h
)

set(ALL_DICT_HEADERS ${STAGE_HEADERS} ${DATAPRODUCT_HEADERS})
list(FILTER ALL_DICT_HEADERS EXCLUDE REGEX "LinkDef\\.h$")

ROOT_GENERATE_DICTIONARY(G__${PROJECT_NAME}
  ${ALL_DICT_HEADERS}
  LINKDEF ${ROOT_LINKDEF}
  OPTIONS -I${CMAKE_CURRENT_SOURCE_DIR}/include -Wno-inconsistent-missing-override
)

target_sources(${PROJECT_NAME} PRIVATE
  ${CMAKE_CURRENT_BINARY_DIR}/G__${PROJECT_NAME}.cxx
)

target_include_directories(${PROJECT_NAME} PRIVATE
  ${CMAKE_CURRENT_BINARY_DIR} # For generated ROOT headers
)

# ---------------- Install Rules ----------------
if(CMAKE_SOURCE_DIR STREQUAL PROJECT_SOURCE_DIR)
  install(TARGETS ${PROJECT_NAME}
    EXPORT ${PROJECT_NAME}Targets
    LIBRARY DESTINATION ${CMAKE_INSTALL_LIBDIR}
    ARCHIVE DESTINATION ${CMAKE_INSTALL_LIBDIR}
    RUNTIME DESTINATION ${CMAKE_INSTALL_BINDIR}
    INCLUDES DESTINATION ${CMAKE_INSTALL_INCLUDEDIR}
  )

  install(FILES
    ${CMAKE_CURRENT_BINARY_DIR}/lib${PROJECT_NAME}.rootmap
    ${CMAKE_CURRENT_BINARY_DIR}/lib${PROJECT_NAME}_rdict.pcm
    DESTINATION ${CMAKE_INSTALL_LIBDIR}
    OPTIONAL
  )

  install(DIRECTORY ${CMAKE_CURRENT_SOURCE_DIR}/include/
    DESTINATION ${CMAKE_INSTALL_INCLUDEDIR}
  )

  install(EXPORT ${PROJECT_NAME}Targets
    FILE ${PROJECT_NAME}Targets.cmake
    NAMESPACE ${PROJECT_NAMESPACE}::
    DESTINATION ${CMAKE_INSTALL_LIBDIR}/cmake/${PROJECT_NAME}
  )

  write_basic_package_version_file(
    ${CMAKE_CURRENT_BINARY_DIR}/${PROJECT_NAME}ConfigVersion.cmake
    VERSION ${PROJECT_VERSION}
    COMPATIBILITY SameMajorVersion
  )

  configure_package_config_file(
    ${CMAKE_CURRENT_SOURCE_DIR}/cmake/Config.cmake.in
    ${CMAKE_CURRENT_BINARY_DIR}/${PROJECT_NAME}Config.cmake
    INSTALL_DESTINATION ${CMAKE_INSTALL_LIBDIR}/cmake/${PROJECT_NAME}
  )

  install(FILES
    ${CMAKE_CURRENT_BINARY_DIR}/${PROJECT_NAME}Config.cmake
    ${CMAKE_CURRENT_BINARY_DIR}/${PROJECT_NAME}ConfigVersion.cmake
    DESTINATION ${CMAKE_INSTALL_LIBDIR}/cmake/${PROJECT_NAME}
  )
endif()
```

---

### 3. ROOT Dictionary

Add your stage and data product classes to `include/analysis_pipeline/my_plugin/LinkDef.h`:

```cpp
#ifdef __CINT__
#pragma link off all globals;
#pragma link off all classes;
#pragma link off all functions;

#pragma link C++ class MyStage+;
#pragma link C++ class dataProducts::MyProduct+;
#endif
```

---

### 4. Build and Install

```bash
./scripts/build.sh
./scripts/install.sh
```

---

### 5. Use in a Pipeline

Reference your plugin in `plugins.json`:

```json
{
  "plugin_libraries": [
    "libmy_plugin.so"
  ]
}
```

The pipeline will load it at runtime, and your stages/data products become available to configure.

---

## Minimal Plugin Example

See [[analysis_pipeline_plugin_example](https://github.com/jaca230/analysis_pipeline_plugin_example)](https://github.com/jaca230/analysis_pipeline_plugin_example) for a minimal reference implementation.

