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
* **Logging:** Configured via `ConfigManager` using `spdlog` with console/file sinks.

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


# Pipeline Data Products

PipelineDataProduct is a container that wraps a TObject along with metadata (name, tags) and provides utilities for reflection, serialization, and thread-safe access. They are the basic unit of the shared storage of all stages in a given analysis pipeline.

## TObjects

We use TObjects to leverage ROOTs build in utilities. These include (but aren't limited to): Reflection through ROOT maps, guaranteed serialization methods, and ease of customization by deriving from a TObject derived class.

Each data product stores a `std::shared_ptr<TObject>` internally. Objects can be set either by transferring ownership of a `std::unique_ptr<TObject>` (`setObject`) or by providing a `std::shared_ptr<TObject>` (`setSharedObject`).

Accessors:

* `getObject()` returns a raw `TObject*` (non-owning).
* `getSharedObject()` returns the shared pointer, preserving reference counts.

Utilities include:

* Getting the class name of the wrapped object (`getClassName`).
* Looking up a specific data member pointer and type via ROOT reflection (`getMemberPointerAndType`).
* Enumerating all data members (`getAllMembers`).

Serialization is supported via ROOT’s `TBufferJSON`, returning a `nlohmann::json` object.

## Tagging

Each product has an internal set of string tags (`std::unordered_set<std::string>`). Methods provided:

* `addTag(tag)`
* `removeTag(tag)`
* `hasTag(tag)`
* `getTags()`

Tags are used for grouping, filtering, and selective removal of products inside the manager.

# Pipeline Data Product Manager

PipelineDataProductManager manages a collection of named products, ensures concurrent safety, and provides a structured interface for producers and consumers of data products.

## Map of Pipeline Data Products

Products are stored in a map:

`std::unordered_map<std::string, ProductEntry> products_;`

Each ProductEntry contains:

* The product itself (`std::unique_ptr<PipelineDataProduct>`).
* A per-product mutex (`std::shared_mutex`) for fine-grained locking.

Operations include:

* `addOrUpdate(name, product)`
* `addOrUpdateMultiple(products)`
* `remove(name)` / `removeMultiple(names)` / `clear()`
* Query functions: `hasProduct`, `hasProducts`, `getAllNames`, `getExistingProducts`
* Extract/remove: `extractProduct(name)` transfers ownership out.

## Locks

The manager provides RAII lock handles for safe concurrent access.

### Read

* `checkoutRead(name)` returns a `PipelineDataProductReadLock`.
* Multiple readers may hold locks simultaneously.
* Provides read-only access (`const PipelineDataProduct*`).

### Write

* `checkoutWrite(name)` returns a `PipelineDataProductWriteLock`.
* Only one writer may hold the lock at a time, excluding readers.
* Provides mutable access (`PipelineDataProduct*`).

Multi-checkout versions (`checkoutReadMultiple`, `checkoutWriteMultiple`) acquire locks in a sorted order to avoid deadlocks.

## Management

Higher-level operations:

* **Serialization:** `serializeAll()` produces a JSON dump of all products. Uses ROOT serialization.
* **Tag management:**

  * `getAllTags()` returns the set of all tags across products.
  * Removal operations: `removeByTag`, `removeExcludingTag`, `removeByTags`, `removeExcludingTags`.
  * Query operations: `getNamesWithTag`, `getNamesWithAnyTags`, `getNamesWithAllTags`, `getNamesWithExactTags`, `getNamesWithNoTags`.

These allow selective cleanup or queries based on semantic grouping of products.


# Stage Configuration

# Logging

