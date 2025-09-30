
# Welcome to the **analysis_pipeline** Wiki

The **analysis_pipeline** is a modular, high-performance C++17 framework for building configurable analysis workflows.
It was originally designed for processing MIDAS events into ROOT data products, but the architecture is general: any data source can be plugged in, and any analysis can be represented as a JSON-configured pipeline.

A given "pipeline" represents a workflow as a [Directional Acyclic Graph](https://en.wikipedia.org/wiki/Directed_acyclic_graph) (DAG) where each node is a stage of the workflow. This design allows for automatic parallelization of the workflow. Stages interact with a data product manager to to read/write data in a thread-safe manner. By deriving stages from as ROOT TObjects, a pipeline can be created from config alone by creating stage classes from reflection on initialization.

<img width="960" height="720" alt="Analysis Pipeline Flow Diagram (4)" src="https://github.com/user-attachments/assets/d5ca2415-cce4-453c-8470-07ec6a4d52ee" />



---

## Key Features

* **JSON Configuration** — define entire pipelines without recompiling.
* **Plugin Architecture** — extend with custom stages and data products.
* **Parallel Execution** — leverages Intel oneTBB for concurrency.
* **ROOT Integration** — use of `TObject`, `TTree`, `TH1`, and reflection.
* **Data Product Manager** — thread-safe exchange of results between stages.
* **Composability** — supports branching, merging, and reusable modules.

---

## Getting Started

1. **Install Dependencies**
   You’ll need ROOT (≥ 6.26), Intel oneTBB, and CMake (≥ 3.14).
   See: [Building the library](./Building-the-analysis_pipeline-library)

2. **Build & Install**
   Clone with submodules and use the provided `scripts/build.sh` and `scripts/install.sh`.

3. **Run a Pipeline**
   Pipelines are configured in JSON. Example:

   ```json
   {
     "pipeline": [
       {
         "id": "random_data",
         "type": "RandomDataGeneratorStage",
         "parameters": { "product_name": "random_values", "min": 0.0, "max": 10.0 },
         "next": ["hist_builder"]
       },
       {
         "id": "hist_builder",
         "type": "TH1BuilderStage",
         "parameters": { "input_product": "random_values", "histogram_name": "random_hist" },
         "next": []
       }
     ]
   }
   ```

   And in `main.cpp`:

   ```cpp
   #include "analysis_pipeline/config/config_manager.h"
   #include "analysis_pipeline/pipeline/pipeline.h"

   int main() {
       auto configManager = std::make_shared<ConfigManager>();
       configManager->loadFiles({"config/pipeline.json"});

       Pipeline pipeline(configManager);
       pipeline.buildFromConfig();
       pipeline.execute();
   }
   ```

---

## Developer Guide

* [Creating a Data Product](./Creating-a-Data-Product)
  Define new `TObject` containers for your analysis.

* [Creating a Stage](./Creating-a-Stage)
  Write processing units that consume/produce data products.

* [Creating a Plugin](./Creating-a-Plugin)
  Package stages and products into shared libraries with CMake + ROOT dictionaries.

* [Creating a Pipeline](./Creating-a-Pipeline)
  Learn how to wire everything together in JSON configs.

* [Interacting with the Data Product Manager](./Interacting-with-Data-Product-Manager)
  Read/write locks, tagging, serialization, and cleanup.

---

## Example Projects

We provide both **apps** (end-to-end executables) and **plugins** (shared libraries).
See: [Examples](./Example-Projects)

---

## Related Repositories

* [analysis_pipeline_core](https://github.com/jaca230/analysis_pipeline_core)
  Low-level stages, base classes, and header-only dependencies.

* [analysis_pipeline_plugin_example](https://github.com/jaca230/analysis_pipeline_plugin_example)
  A minimal reference plugin (great starting point).

---



