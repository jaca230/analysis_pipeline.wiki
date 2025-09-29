Here’s a cleaned-up rewrite of your wiki page with the missing structural pieces integrated, examples kept minimal, and the flow tightened up. You can paste this directly into your wiki.

---

# Stages

Stages are the building blocks of the analysis pipeline. Each stage encapsulates a discrete processing step, consuming and/or producing `PipelineDataProduct`s. Stages are linked in a directed acyclic graph (DAG) to define data flow.

---

## BaseStage

`BaseStage` is the abstract base class for all stages. It inherits from `TObject` to enable ROOT reflection and dictionary features.

### Key Interface

* `Init(parameters, dataProductManager)` — initialize the stage with JSON parameters and a pointer to the shared `PipelineDataProductManager`.
* `Process()` — pure virtual method; implements the processing logic.
* `Name()` — pure virtual method; returns a string identifier for the stage.
* `OnInit()` — optional hook called after `Init` for derived-class initialization.
* `getDataProductManager()` — access the shared product manager for reading/writing data products.

### Member Variables

* `PipelineDataProductManager* dataProductManager_` — pointer to shared manager (not owned).
* `nlohmann::json parameters_` — JSON parameters specific to the stage.

---

## BaseInputStage

`BaseInputStage` extends `BaseStage` for stages that receive external input (e.g., from a DAQ system or file).

### Key Interface

* `SetInput(const InputBundle& input)` — injects external data into the stage before execution.

`BaseInputStage` is still abstract and must implement `Process()` and `Name()` from `BaseStage`.

### InputBundle

`InputBundle` is a type-erased key/value store used to pass external data into input stages:

* `set(key, value)` — store any type.
* `get<T>(key)` — retrieve with type safety.
* Supports presence checks, removal, and debugging via `describe()`.

---

## Built-In Example Stages

These illustrate how to implement concrete stages:

* `RandomDataGeneratorStage` — produces random numbers into a product.
* `TH1BuilderStage` — fills ROOT histograms from a numeric field in a product.
* `ClearProductsStage` — removes products by name or tag mid-pipeline, enabling lifecycle control.

---

## How the Pipeline Executes Stages

### StageNode

Each stage is wrapped in a `StageNode` for the TBB flow graph:

* Holds a reference to the underlying `BaseStage`.
* Exposes a `tbb::flow::continue_node` that calls the stage’s `Process()` method.
* Provides `try_put()` to trigger execution.

### Pipeline

The `Pipeline` class manages stages and their execution graph:

* **Stage Creation:** `createStageInstance(type, parameters)` uses ROOT reflection to dynamically instantiate stage classes from type strings.
* **Graph Building:** Stages are wrapped in `StageNode`s and connected via `make_edge` according to `next` dependencies.
* **Input Stages:** Automatically detected (`dynamic_cast<BaseInputStage*>`) and collected for data injection through `setInputData(input)`.
* **Execution:** `execute()` triggers all start nodes and waits for the graph to complete.
* **Parallelism & ROOT Thread Safety:**

  * Parallel execution occurs automatically when branching nodes or multiple start nodes exist.
  * `ROOT::EnableThreadSafety()` is enabled only if parallelism is required.
* **Logging:** Configured through `ConfigManager` (see Logging section).
* **Plugins:** Stage classes are exposed through ROOT dictionaries (`LinkDef.h`) and loaded dynamically from libraries listed in `plugins.json`.

### Key Members

* `graph_` — TBB flow graph.
* `nodes_` — stage ID → `StageNode`.
* `stages_` — stage ID → `unique_ptr<BaseStage>`.
* `input_stages_` — vector of `BaseInputStage*`.
* `incomingCount_` — edge counts.
* `startNodes_` — stages with zero incoming edges.

---

# Pipeline Data Products

A `PipelineDataProduct` wraps a `TObject` with metadata (name, tags) and provides reflection, serialization, and thread-safe access. They are the shared unit of data exchange across stages.

### TObjects

We rely on ROOT’s `TObject` ecosystem for:

* Reflection and type discovery.
* Built-in serialization.
* Extension via inheritance.

Internally, products store a `std::shared_ptr<TObject>`:

* `getObject()` — raw pointer (non-owning).
* `getSharedObject()` — shared pointer (reference counted).

Utilities:

* `getClassName()`, `getMemberPointerAndType()`, `getAllMembers()`.
* JSON serialization via `TBufferJSON`.

### Tagging

Products support tagging for grouping and lifecycle control:

* `addTag`, `removeTag`, `hasTag`, `getTags`.

Tags allow filtering, queries, and selective removal in the manager or via `ClearProductsStage`.

---

# Pipeline Data Product Manager

Manages all products and enforces concurrency safety.

### Internal Map

`std::unordered_map<std::string, ProductEntry> products_;`
Each entry contains:

* `std::unique_ptr<PipelineDataProduct> product`.
* `std::shared_mutex` for per-product locking.

### Locking

* `checkoutRead(name)` — multiple concurrent readers.
* `checkoutWrite(name)` — exclusive writer.
* Multi-checkout versions acquire locks in sorted order to avoid deadlocks.

### Management

* `addOrUpdate`, `remove`, `clear`, `extractProduct`.
* Batch operations supported.
* Serialization: `serializeAll()` dumps to JSON.
* Tag-based operations: query/remove by single or multiple tags.

---

# Stage Configuration

Stages are parameterized through JSON blocks. Each entry includes:

* `"id"` — unique identifier in the DAG.
* `"type"` — maps to a C++ stage class (resolved via ROOT plugin system).
* `"parameters"` — passed directly into `BaseStage::Init`.
* `"next"` — downstream edges in the graph.

Example:

```json
{
  "id": "random_data",
  "type": "RandomDataGeneratorStage",
  "parameters": {
    "product_name": "random_values",
    "min": 0.0,
    "max": 10.0,
    "seed": 1234
  },
  "next": ["hist_builder"]
}
```

---

# Logging

Logging is configured via the config file and set up by `ConfigManager` using `spdlog`. Both console and file sinks are supported.

Example config:

```json
{
  "logger": {
    "name": "Pipeline_Logger",
    "level": "debug",
    "pattern": "[%Y-%m-%d %H:%M:%S.%e] [%^%l%$] %v",
    "sinks": {
      "console": { "enabled": true, "color": true },
      "file": {
        "enabled": false,
        "filename": "logs/app.log",
        "max_size": 10485760,
        "max_files": 3
      }
    }
  }
}
```

---

# ConfigManager

The `ConfigManager` is responsible for loading and merging JSON configuration files:

* Merges multiple sources into one consistent configuration.
* Validates pipeline structure.
* Extracts stage configs, logger config, and plugin library list.
* Provides these to the pipeline builder.

---

# Summary

This framework ensures:

* Safe, fine-grained concurrency via per-product locks and TBB.
* Clear separation of data (products) from processing (stages).
* Extensibility via ROOT plugin system and stage discovery.
* Lifecycle management of products (tags, clear stages).
* Configurable logging and flexible configuration merging.

---

Do you want me to also add a **diagram-style summary** (boxes for Stages → Data Products → Manager → Pipeline Graph) so newcomers can visualize the relationships?
