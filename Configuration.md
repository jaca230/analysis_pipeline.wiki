# Pipeline Configuration

The pipeline is configured entirely through JSON files, merged and validated by the `ConfigManager`. This allows pipelines to be described declaratively without touching C++ code.

---

## Structure of a Configuration File

A configuration file typically contains three sections:

1. **`pipeline`** — defines the set of stages and their connections.
2. **`logger`** — sets up global logging.
3. **`plugins`** — lists external libraries that provide additional stages.

Each section is optional, but a valid pipeline requires at least the `pipeline` section.

---

## Stages

Stages are parameterized through JSON blocks inside the `pipeline` section.
Each entry includes:

* `"id"` — unique identifier in the DAG.
* `"type"` — maps to a C++ stage class (resolved via ROOT plugin system).
* `"parameters"` — passed directly into `BaseStage::Init`.
* `"next"` — list of downstream stage IDs in the graph.

### Example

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

## Logging

Logging is configured via the `logger` block and set up by `ConfigManager` using `spdlog`. Both console and file sinks are supported.

### Example

```json
{
  "logger": {
    "name": "Pipeline_Logger",
    "level": "debug",
    "pattern": "[%Y-%m-%d %H:%M:%S.%e] [%^%l%$] %v",
    "sinks": {
      "console": { "enabled": true, "color": true },
      "file": {
        "enabled": true,
        "filename": "logs/app.log",
        "max_size": 10485760,
        "max_files": 3
      }
    }
  }
}
```

* `name` — global logger name.
* `level` — minimum log severity (`trace`, `debug`, `info`, `warn`, `error`).
* `pattern` — output format string.
* `sinks.console` — toggles colored console logging.
* `sinks.file` — enables rolling file logs with size and retention limits.

---

## Plugins

Stages are discovered dynamically via ROOT dictionaries. The `plugins` section lists shared libraries to load at runtime.

### Example

```json
{
  "plugins": [
    "libanalysis_pipeline_core.so",
    "libanalysis_pipeline_stages.so",
    "libmy_custom_stages.so"
  ]
}
```

This allows extending the pipeline with new stages without modifying the framework itself.

---

## Multi-File Configuration

The `ConfigManager` supports loading and merging multiple JSON files. This enables separation of concerns, for example:

* `pipeline.json` — defines the DAG.
* `logger.json` — defines logging.
* `plugins.json` — lists plugin libraries.

When merged, later files override earlier ones.

### Example Startup

```bash
./my_pipeline_app --config pipeline.json logger.json plugins.json
```

---

## Validation

The `ConfigManager` validates the merged configuration:

* Ensures all stage IDs are unique.
* Ensures all `next` references point to valid stage IDs.
* Ensures required fields (`id`, `type`) are present.
* Confirms logger and plugin sections are well-formed.

Invalid configs will throw errors before the pipeline is built.

---

# Summary

Configuration defines the pipeline without code changes:

* **Stages** — DAG structure, parameters, and dependencies.
* **Logging** — global log behavior.
* **Plugins** — load additional stage libraries.
* **ConfigManager** — merges multiple files, validates, and provides the final configuration to the pipeline.

---
