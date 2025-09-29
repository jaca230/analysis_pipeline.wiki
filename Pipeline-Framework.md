# Stages

Stages are the building blocks of the analysis pipeline. Each stage encapsulates a discrete processing step, consuming and/or producing `PipelineDataProduct`s. Stages are linked in a directed acyclic graph (DAG) to define data flow.

---

## BaseStage

`BaseStage` is the abstract base class for all stages. It inherits from `TObject` to enable ROOT reflection and dictionary features.

### Key Interface

* `Init(parameters, dataProductManager)` — initialize the stage with JSON parameters and a pointer to the shared `PipelineDataProductManager`.
* `Process()` — pure virtual method; implements the processing logic.
* `Name()` — pure virtual method; returns a string identifier for the stage.
* `OnInit()` — Hook called after `Init`. This is where derived class initialization implementation goes.
* `getDataProductManager()` — access the shared product manager for reading/writing data products.

### Member Variables

* `PipelineDataProductManager* dataProductManager_` — pointer to shared manager (not owned). The `Pipeline` owns this and gives a pointer to all stages.
* `nlohmann::json parameters_` — JSON parameters specific to the stage.

---

## BaseInputStage

`BaseInputStage` extends `BaseStage` for stages that receive external input (e.g., from a DAQ system like MIDAS or file).

### Key Interface

* `SetInput(const InputBundle& input)` — injects external data into the stage before execution.

`BaseInputStage` is still abstract and must implement `Process()` and `Name()` from `BaseStage`.

### InputBundle

`InputBundle` is a type-erased key/value store used to pass external data into input stages:

* `set(key, value)` — store any type.
* `get<T>(key)` — retrieve with type safety.
* Supports presence checks, removal, and debugging via `describe()`.

The main purpose of an input bundle is to allow for inputs that are not TObjects to be processed by a stage. Please note that all input stages (stages that derive from `BaseInputStage`) share access to the same `InputBundle`. If a user needs multiple inputs, then they should be included in the same `InputBundle`.

---

## How the Pipeline Executes Stages

A framework user should not need to interact with the internals of the pipeline. However it is still good to know what's going on behind the scenes. This section provides a short summary of that.

### StageNode

Each stage is wrapped in a `StageNode` for the TBB flow graph:

* Holds a reference to the underlying `BaseStage`.
* Exposes a `tbb::flow::continue_node` that calls the stage’s `Process()` method.
* Provides `try_put()` to trigger execution.

### Pipeline

The `Pipeline` class manages stages and their execution graph:

* **Stage Creation:** `createStageInstance(type, parameters)` uses ROOT reflection to dynamically instantiate stage classes from type strings.
* **Graph Building:** Stages are wrapped in `StageNode`s and connected via `make_edge` according to `next` dependencies.
* **Input Stages:** Automatically detected (`dynamic_cast<BaseInputStage*>`) and collected for data injection through `setInputData(input)`. All input stages share the same 
* **Execution:** `execute()` triggers all start nodes and waits for the graph to complete.
* **Parallelism & ROOT Thread Safety:**

  * Parallel execution occurs automatically when branching nodes or multiple start nodes exist.
  * `ROOT::EnableThreadSafety()` is enabled only if parallelism is required.
* **Logging:** Configured through `ConfigManager` (see Logging section).
* **Plugins:** Stage classes are exposed through ROOT dictionaries (`LinkDef.h`) and loaded dynamically from libraries listed in `plugins.json`.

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
* Serialization: `serializeAll()` dumps to JSON.
* Tag-based operations: query/remove by single or multiple tags.

---