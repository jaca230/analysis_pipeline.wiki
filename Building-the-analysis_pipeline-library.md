# Building the `analysis_pipeline` Library

The `analysis_pipeline` project depends on several external packages. This page outlines the prerequisites and where to find installation instructions, followed by the steps to build the library itself.

---

## Prerequisites

### [ROOT](https://root.cern/)

The pipeline relies on [ROOT](https://root.cern/) for `TObject` integration, reflection, and histogramming.

* Required version: **6.26 or newer** (C++17 compatible).
* ROOT must be discoverable via CMake (`find_package(ROOT REQUIRED)`), which means you need to source the `thisroot.sh` script after installation.
* Installation instructions: see the [[ROOT installation guide](https://root.cern/install/)](https://root.cern/install/).

---

### Intel TBB

The pipeline uses Intel oneTBB for parallel scheduling (`tbb::flow::graph`).

* Required: **oneTBB 2021+** (threading building blocks).
* Installation options:

  * On Linux: available via package managers (`apt install libtbb-dev`, `dnf install tbb-devel`).
  * On macOS: install via Homebrew (`brew install tbb`).
  * From source: see [[oneTBB GitHub releases](https://github.com/oneapi-src/oneTBB)](https://github.com/oneapi-src/oneTBB).

---

### analysis_pipeline_core

The core functionality (data products, locking, base stages) is factored into a separate library: [[analysis_pipeline_core](https://github.com/jaca230/analysis_pipeline_core)](https://github.com/jaca230/analysis_pipeline_core).

* You must build and install `analysis_pipeline_core` first.
* It provides the headers and libraries that `analysis_pipeline` links against.
* See that repository’s build instructions for details.

---

## Build Steps

Once prerequisites are available:

```bash
git clone https://github.com/jaca230/analysis_pipeline.git
cd analysis_pipeline
mkdir build && cd build
cmake .. -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=../install
make -j$(nproc)
make install
```

This will install the library and CMake export targets under `install/`. Other projects can then use:

```cmake
find_package(analysis_pipeline REQUIRED)
```

to link against it.

---

## Notes

* All dependencies are modern CMake packages. If CMake cannot locate ROOT or TBB, ensure their `cmake/` package files are in your `CMAKE_PREFIX_PATH`.
* Both `analysis_pipeline` and `analysis_pipeline_core` use **CPM.cmake** to fetch header-only dependencies (e.g. `spdlog`, `nlohmann_json`) automatically. You don’t need to install those manually.

