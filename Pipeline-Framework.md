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
* `getDataProductManager()` — provides access to the shared product manager for reading/writing data products.

### Member Variables

* `PipelineDataProductManager* dataProductManager_` — pointer to shared manager (not owned by the stage).
* `nlohmann::json parameters_` — JSON parameters specific to the stage.

---

## BaseInputStage

`BaseInputStage` extends `BaseStage` for stages that receive external input (e.g., from a DAQ system or file).

### Key Interface

* `SetInput(const InputBundle& input)` — injects external data into the stage before execution.

`BaseInputStage` is still abstract and must implement `Process()` and `Name()` from `BaseStage`.

---

## How the Pipeline Automatically Converts Stages to Flow Graph

### StageNode

Each stage is wrapped in a `StageNode` for the TBB flow graph:

* Holds a reference to the underlying `BaseStage`.
* Exposes a `tbb::flow::continue_node` that calls the stage’s `Process()` method.
* Provides `try_put()` to trigger execution in the graph.

### Pipeline

The `Pipeline` class manages stages and their execution graph:

* **Stage Creation:** `createStageInstance(type, parameters)` uses ROOT reflection to instantiate stages dynamically from type strings.
* **Graph Building:** Stages are wrapped in `StageNode`s and connected via `make_edge` according to `next` dependencies.
* **Input Stages:** Detected automatically via `dynamic_cast<BaseInputStage*>` and stored in `input_stages_`. External data is injected via `setInputData(input)`.
* **Execution:** `execute()` triggers all start nodes and waits for the graph to complete.
* **Parallelism & ROOT Thread Safety:**

  * Parallel execution is detected automatically if there are branching nodes or multiple start nodes.
  * `ROOT::EnableThreadSafety()` is called only if parallelism is detected and the thread-safety flag is enabled.
* **Logging:** Integrated through the configuration system (see Logging section).

### Summary of Key Members

* `graph_` — TBB flow graph.
* `nodes_` — map of stage ID to `StageNode`.
* `stages_` — map of stage ID to `unique_ptr<BaseStage>`.
* `input_stages_` — vector of `BaseInputStage*`.
* `incomingCount_` — counts of edges entering each node.
* `startNodes_` — stage IDs with zero incoming edges.

---

This structure ensures:

* Safe, thread-aware execution with TBB.
* Clear separation of data (via `PipelineDataProductManager`) and processing logic (via stages).
* Extensibility via dynamic stage loading through ROOT dictionaries.
* Configurable logging and plugin support.

---

# Pipeline Data Products

A `PipelineDataProduct` wraps a `TObject` with metadata (name, tags) and provides reflection, serialization, and thread-safe access. They are the shared unit of data storage across stages.

## TObjects

We rely on ROOT’s `TObject` ecosystem for:

* Reflection and type discovery.
* Built-in serialization.
* Customization via inheritance.

Internally, products store a `std::shared_ptr<TObject>`. Access patterns:

* `getObject()` — raw pointer (non-owning).
* `getSharedObject()` — shared pointer (reference counted).

Utilities:

* `getClassName()`, `getMemberPointerAndType()`, `getAllMembers()`.
* Serialization via `TBufferJSON` to `nlohmann::json`.

## Tagging

Each product supports tagging for semantic grouping.

* `addTag`, `removeTag`, `hasTag`, `getTags`.
* Tags allow filtering, queries, and selective removal in the manager.

---

# Pipeline Data Product Manager

Manages all products and enforces concurrency safety.

## Internal Map

`std::unordered_map<std::string, ProductEntry> products_;`
Each entry holds:

* `std::unique_ptr<PipelineDataProduct> product`.
* `std::shared_mutex` for fine-grained locking.

Operations:

* `addOrUpdate`, `remove`, `clear`, `getAllNames`, `extractProduct`.
* Batch operations for multiple products.

## Locks

* `checkoutRead(name)` — multiple concurrent readers allowed.
* `checkoutWrite(name)` — exclusive writer lock.
* Multi-checkout versions avoid deadlocks via sorted acquisition.

## Management

* Serialization: `serializeAll()` dumps products to JSON.
* Tag management: query/remove products by tags.

---

# Stage Configuration

Stages are parameterized through JSON blocks in the config file.
Each stage entry includes:

* `"id"` — unique identifier in the DAG.
* `"type"` — maps to a C++ stage class (loaded from plugin libraries).
* `"parameters"` — passed directly into `BaseStage::Init`.
* `"next"` — downstream edges in the graph.

Example:

```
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

Logging is configured entirely via the config file and set up by `ConfigManager` using `spdlog`. Both console and file sinks are supported.

Example config:

```
{
  "logger": {
    "name": "Pipeline_Logger",
    "level": "debug",
    "pattern": "[%Y-%m-%d %H:%M:%S.%e] [%^%l%$] %v",
    "sinks": {
      "console": {
        "enabled": true,
        "color": true
      },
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

* `name`: global logger name.
* `level`: minimum log severity (`trace`, `debug`, `info`, `warn`, `error`).
* `pattern`: output format string.
* `console`: toggles colored console logging.
* `file`: enables rolling file logs with max size and retention.

The logger instance is constructed once at pipeline startup and injected everywhere via the config manager.
