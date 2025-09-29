
# Building the `analysis_pipeline` Library

The `analysis_pipeline` project is a modular, high-performance C++17 framework for building configurable analysis pipelines. It builds on top of **ROOT**, **Intel oneTBB**, and the companion library [analysis_pipeline_core](https://github.com/jaca230/analysis_pipeline_core).

This page outlines the prerequisites and where to find installation instructions, followed by the steps to build the library itself.

---

## Prerequisites

### ROOT

* Provides `TObject`, reflection/dictionary support, and histogramming.
* Required components: **Core**, **RIO**, **Tree**, and **Hist**.
* Version: **6.26+** (must support C++17).
* Installation: see the [ROOT installation guide](https://root.cern/install/).
* Ensure you source ROOT’s `thisroot.sh` so that CMake can discover it.

---

### Intel oneTBB

* Provides the `tbb::flow::graph` used for parallel execution of stages.
* Version: **oneTBB 2021 or newer** recommended.
* Installation:

  * Linux: `apt install libtbb-dev` or `dnf install tbb-devel`.

  * Source: [oneTBB GitHub releases](https://github.com/oneapi-src/oneTBB).

---

### analysis_pipeline_core

* The low-level companion library: defines base stages, data product types, and locking infrastructure.
* Must be built and installed **before** building `analysis_pipeline`.
* Repository: [[analysis_pipeline_core](https://github.com/jaca230/analysis_pipeline_core)](https://github.com/jaca230/analysis_pipeline_core).
* See its README for full build instructions.

---

### Other Dependencies

* **CMake** ≥ 3.14
* **Git** (for submodules)
* **spdlog** (≥ 1.13.0) — fetched automatically via CMake/CPM in `analysis_pipeline_core`.
* **nlohmann_json** (≥ 3.11.3) — also fetched automatically in `analysis_pipeline_core`.
  No manual install required for these.

---

## Build Steps

Clone with submodules (recommended):

```bash
git clone --recursive https://github.com/jaca230/analysis_pipeline.git
cd analysis_pipeline
```

Use the helper scripts to build and install:

```bash
./scripts/build.sh
./scripts/install.sh
```

These scripts configure CMake, compile the code, and install the library with proper CMake export targets.

---

## Using the Library

In your own project’s `CMakeLists.txt`:

```cmake
find_package(analysis_pipeline REQUIRED)
find_package(analysis_pipeline_core REQUIRED)

add_executable(my_app src/main.cpp)

target_link_libraries(my_app PRIVATE
    analysis_pipeline::analysis_pipeline
    analysis_pipeline::analysis_pipeline_core
)
```

CMake will pull in all required include paths and transitive dependencies (ROOT, TBB, spdlog, nlohmann_json).

---
