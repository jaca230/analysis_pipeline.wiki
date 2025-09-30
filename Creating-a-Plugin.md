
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

### 2. `CMakeLists.txt`

* Define a shared library target.
* Link against `analysis_pipeline_core`, ROOT, and any other dependencies.
* Generate the ROOT dictionary from all stage/data product headers plus `LinkDef.h`.
* Export the target for use by `find_package`.

---

### 3. ROOT Dictionary

Add all stage and product classes in your `include/analysis_pipeline/my_plugin/LinkDef.h`:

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

Use the helper scripts:

```bash
./scripts/build.sh
./scripts/install.sh
```

This will generate the shared library, dictionary files (`.pcm`, `.rootmap`), and install CMake targets.

---

### 5. Use in a Pipeline

Reference the plugin library in `config/plugins.json`:

```json
{
  "plugin_libraries": [
    "libmy_plugin.so"
  ]
}
```

The pipeline will load it at runtime, and any stages or data products defined inside become available for use in `pipeline.json`.

---

## Minimal Plugin Example

See [[analysis_pipeline_plugin_example](https://github.com/jaca230/analysis_pipeline_plugin_example)](https://github.com/jaca230/analysis_pipeline_plugin_example) for a minimal reference implementation. It defines one simple stage (`ConstantValueStage`), has a proper `LinkDef.h` in `include/analysis_pipeline/example_plugin/`, and mirrors the header layout under `src/`.
