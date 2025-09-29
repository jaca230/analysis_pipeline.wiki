
# Building the `analysis_pipeline` Library

The `analysis_pipeline` project is a modular, high-performance C++17 framework for building configurable analysis pipelines. It builds on top of **ROOT**, **Intel oneTBB**, and the companion library [`[analysis_pipeline_core](https://github.com/jaca230/analysis_pipeline_core)`](https://github.com/jaca230/analysis_pipeline_core).

This page outlines the prerequisites and where to find installation instructions, followed by the steps to build the library itself.

---

## Prerequisites

### ROOT

* Provides `TObject`, reflection/dictionary support, and histogramming.
* Required components: **Core**, **RIO**, **Tree**, and **Hist**.
* Version: **6.26+** (must support C++17).
* Installation: see the [[ROOT installation guide](https://root.cern/install/)](https://root.cern/install/).
* Ensure you source ROOT’s `thisroot.sh` so that CMake can discover it.

---

### Intel oneTBB

* Provides the `tbb::flow::graph` used for parallel execution of stages.
* Version: **oneTBB 2021 or newer** recommended.
* Installation:

  * Linux: `apt install libtbb-dev` or `dnf install tbb-devel`.
  * macOS: `brew install tbb`.
  * Source: [[oneTBB GitHub releases](https://github.com/oneapi-src/oneTBB)](https://github.com/oneapi-src/oneTBB).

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

Build and install:

```bash
mkdir build && cd build
cmake .. -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=../install
make -j$(nproc)
make install
```

This will install the library under `install/` with proper CMake export targets.

---

## Using the Library

In your own project’s `CMakeLists.txt`:

```cmake
find_package(analysis_pipeline REQUIRED)

add_executable(my_app src/main.cpp)
target_link_libraries(my_app PRIVATE analysis_pipeline::analysis_pipeline)
```

CMake will pull in all required include paths and transitive dependencies (ROOT, TBB, etc.).

---

## Notes

* If CMake cannot find ROOT or TBB, add them to your `CMAKE_PREFIX_PATH`.
* The framework uses **plugin libraries** for stages. You will need to create a `plugins.json` to load the stage libraries at runtime (see the Configuration page).
* Development tip: run `cmake -DCMAKE_EXPORT_COMPILE_COMMANDS=ON` to generate `compile_commands.json` for IDEs (VSCode, CLion).

---

## Relation to `analysis_pipeline_core`

`analysis_pipeline_core` provides:

* Base stage types (`BaseStage`, `BaseInputStage`)
* Pipeline data product types and thread-safe managers
* Basic built-in stages (e.g. `DummyStage`, `RandomDataGeneratorStage`)

`analysis_pipeline` builds on this to provide:

* Pipeline orchestration (graph building, execution, config manager)
* Plugin loading system
* Example stages and end-to-end workflow assembly

Both libraries follow modern CMake export conventions and can be used standalone or as submodules.

