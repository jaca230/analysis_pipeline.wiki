# Creating a Plugin

A plugin is a shared library that provides new stages and/or data products. It follows the same CMake and ROOT dictionary conventions as the core framework.

## Steps to Create a Plugin

1. **Project Layout**

   ```
   my_plugin/
   ├── CMakeLists.txt
   ├── include/analysis_pipeline/my_plugin/
   │   ├── stages/
   │   │   └── my_stage.h
   │   └── data_products/
   │       └── my_product.h
   └── src/
       ├── my_stage.cpp
       ├── my_product.cpp
       └── LinkDef.h
   ```

2. **CMakeLists.txt**

   * Define a shared library target.
   * Link against `analysis_pipeline_core`, ROOT, and any other dependencies.
   * Generate the ROOT dictionary.
   * Install/export targets for CMake integration.

3. **ROOT Dictionary**
   Add all stage and product headers to `LinkDef.h`:

   ```cpp
   #ifdef __CINT__
   #pragma link off all globals;
   #pragma link off all classes;
   #pragma link off all functions;

   #pragma link C++ class MyStage+;
   #pragma link C++ class dataProducts::MyProduct+;
   #endif
   ```

4. **Build and Install**

   ```bash
   ./scripts/build.sh
   ./scripts/install.sh
   ```

5. **Use in a Pipeline**
   Add the compiled plugin library path to `plugins.json` so the pipeline can load it at runtime.

## Minimal Plugin Example

See [analysis_pipeline_plugin_example](https://github.com/jaca230/analysis_pipeline_plugin_example) for a minimal reference implementation.