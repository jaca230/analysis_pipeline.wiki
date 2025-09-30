# Creating a Pipeline

Pipelines are defined declaratively in JSON. Each configuration specifies which stages to use, how they connect, and which plugins to load. This allows building and modifying analysis workflows without recompiling code.

---

## Configuration Files

The configuration is flexible:

* You can keep everything in **one JSON file** (most common).
* Or split into multiple files (`pipeline.json`, `plugins.json`, `logger.json`) and merge them at runtime.

The `ConfigManager` supports both approaches:

```cpp
std::vector<std::string> configs = {
    "config/pipeline.json",
    "config/logger.json",
    "config/plugins.json"
};
configManager->loadFiles(configs);
```

or simply:

```cpp
configManager->loadFiles({"config/full_config.json"});
```

---

## Structure of a Pipeline Config

Each stage entry in `"pipeline"` has:

* `"id"` — unique identifier in the DAG.
* `"type"` — class name of the stage (must exist in a loaded plugin or in core).
* `"parameters"` — stage-specific options, passed to `BaseStage::Init`.
* `"next"` — list of downstream stage IDs.

### Example: Random data → histogram

```json
{
  "logger": {
    "name": "Pipeline_Logger",
    "level": "debug"
  },
  "plugin_libraries": [
    "../build/examples/example_plugin/libexample_pipeline_plugin.so"
  ],
  "pipeline": [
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
    },
    {
      "id": "hist_builder",
      "type": "TH1BuilderStage",
      "parameters": {
        "input_product": "random_values",
        "histogram_name": "random_hist",
        "value_key": "fVal",
        "title": "Random Data Histogram",
        "bins": 50,
        "min": 0.0,
        "max": 10.0
      },
      "next": []
    }
  ]
}
```

This single file defines logging, plugin loading, and the pipeline itself.

---

## Example: MIDAS Event Unpacking Pipeline

More complex pipelines can branch and use multiple plugins. Here is a snippet that converts MIDAS banks into Nalu products and clears intermediate byte streams:

```json
{
  "plugin_libraries": [
    "build/lib/libmidas_event_unpacker_plugin.so",
    "build/lib/libunpacker_data_products_core.so",
    "build/lib/libunpacker_data_products_nalu.so",
    "build/lib/libunpacker_stages_core.so",
    "build/lib/libunpacker_stages_nalu.so"
  ],
  "pipeline": [
    {
      "id": "event_to_byte_stream",
      "type": "MidasEventToByteStreamStage",
      "parameters": {
        "metadata_product_name": "event_metadata",
        "bank_product_name_prefix": "bytestream_bank_"
      },
      "next": ["unpack_AD00", "unpack_AT00"]
    },
    {
      "id": "unpack_AD00",
      "type": "ByteStreamToNaluEventStage",
      "parameters": {
        "input_byte_stream_product_name": "bytestream_bank_AD%0",
        "output_product_name": "NaluEvent"
      },
      "next": ["cleanup_bytestream"]
    },
    {
      "id": "unpack_AT00",
      "type": "ByteStreamToNaluTimeStage",
      "parameters": {
        "input_byte_stream_product_name": "bytestream_bank_AT%0",
        "output_product_name": "NaluTime"
      },
      "next": ["cleanup_bytestream"]
    },
    {
      "id": "cleanup_bytestream",
      "type": "ClearProductsStage",
      "parameters": {
        "tags": ["built_by_midas_event_to_bytestream_stage", "byte_stream"]
      },
      "next": []
    }
  ]
}
```

---

## Running a Pipeline

How you run the pipeline depends on your **app’s `main.cpp`**.
Typical pattern:

```cpp
auto configManager = std::make_shared<ConfigManager>();
configManager->loadFiles({"config/pipeline.json"});

Pipeline pipeline(configManager);
pipeline.buildFromConfig();
pipeline.execute();
```

Different apps (e.g., file unpackers, nearline processors, ZMQ publishers) embed the pipeline differently. There’s no single `run.sh` — each project provides its own entry point.

---

## Accessing Pipeline Output

After calling `pipeline.execute()`, results are stored in the shared `PipelineDataProductManager`.

### 1. Querying Products by Name

```cpp
auto& dpm = pipeline.getDataProductManager();

if (dpm.hasProduct("random_values")) {
    auto lock = dpm.checkoutRead("random_values");
    const TObject* obj = lock->getObject();
    obj->Print();
}
```

### 2. Iterating Over All Products

```cpp
for (const auto& name : dpm.getAllNames()) {
    auto lock = dpm.checkoutRead(name);
    std::cout << "Product: " << name
              << " (type = " << lock->getClassName() << ")\n";
}
```

### 3. Serializing to JSON

```cpp
auto jsonData = pipeline.getDataProductManager().serializeAll();
std::cout << jsonData.dump(2) << std::endl;
```

This is useful for monitoring, debugging, or sending results to another service.

---

## Clearing Products Between Iterations

If you call `execute()` repeatedly (e.g. for streaming events or looping over files), you often want to reset the manager.

```cpp
// Clear all products
pipeline.getDataProductManager().clear();

// Or selectively clear, keeping only products with certain tags
std::set<std::string> keepTags = {"histogram"};
pipeline.getDataProductManager().removeExcludingTags(keepTags);
```

You can also insert a `ClearProductsStage` in your pipeline config to automate this cleanup step between runs.

---

## Putting It Together

A typical loop looks like this:

```cpp
for (int i = 0; i < 5; ++i) {
    pipeline.execute();

    auto jsonData = pipeline.getDataProductManager().serializeAll();
    std::cout << "[Run " << i << "]\n" << jsonData.dump(2) << std::endl;

    pipeline.getDataProductManager().clear();
}
```

---
