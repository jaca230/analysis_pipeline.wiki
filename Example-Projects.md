# Example Projects

This page collects example applications and plugins built with the `analysis_pipeline` framework. They serve as references for building your own apps and plugins.

---

## Example Applications

These repositories show how to assemble and run complete pipelines as standalone executables.

| Name                                                                          | Description                                                                                         | Learning Focus                                             |
| ----------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- | ---------------------------------------------------------- |
| [zmq_publisher](https://github.com/PIONEER-Experiment/zmq_publisher)         | Publishes ROOT pipeline data products over ZeroMQ for online/remote monitoring.                     | External I/O integration, CPM based building, pipeline configurations, plugin loading, etc.                  |
| [midas_file_unpacker_app](https://github.com/jaca230/midas_file_unpacker_app) | Command-line app to unpack MIDAS `.mid` or `.mid.lz4` files into ROOT TTrees using pipeline stages. | External I/O integration, CPM based building, pipeline configurations, plugin loading, etc.         |
| [midas_file_nearline_app](https://github.com/jaca230/midas_file_nearline_app) | Skeleton nearline processing app (no analysis logic implimented).                                           | Project scaffolding, starting point for simple workflows/scripts |

---

## Example Plugins

Plugins extend the pipeline with new stages and/or data products. Each repository is a standalone CMake project that can be built and installed, then loaded at runtime via `plugins.json`.

**WARNING**: some of these may be dated an no longer work. Also many are not well documented.

| Name                                                                                                    | Description                                                             | Learning Focus                           |
| ------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------- | ---------------------------------------- |
| [analysis_pipeline_plugin_example](https://github.com/jaca230/analysis_pipeline_plugin_example)         | Minimal example plugin with a simple stage.                             | Best starting point for writing a plugin |
| [unpacker_data_products_core](https://github.com/jaca230/unpacker_data_products_core)                   | Defines core unpacker data products.                                    | ROOT data products in a plugin                 |
| [unpacker_stages_core](https://github.com/jaca230/unpacker_stages_core)                                 | Core stages for unpacking raw data.                                     | unpacking stages in a plugin                  |
| [unpacker_data_products_nalu](https://github.com/jaca230/unpacker_data_products_nalu)                   | Data products specific to the NALU digitizer.                           | Hardware-specific ROOT data products in a plugin        |
| [unpacker_stages_nalu](https://github.com/jaca230/unpacker_stages_nalu)                                 | Stages for processing NALU digitizer data.                              | Hardware-specific unpacking stages in a plugin             |
| [midas_event_unpacker_plugin](https://github.com/jaca230/midas_event_unpacker_plugin)                   | Plugin for unpacking MIDAS events into pipeline products.               | MIDAS integration, Input stage example                        |
| [sbfoster_midas_event_unpacker_plugin](https://github.com/jaca230/sbfoster_midas_event_unpacker_plugin) | Unpacker plugin with alternative unpacking logic from another library by sbfoster12      | Linking with custom libraries           |
| [HDSoC_pipeline_plugin](https://github.com/jaca230/HDSoC_pipeline_plugin)                               | Stages for handling HDSoC digitizer board data.                         | Histogramming stages, waveform processing stages, etc.                |
| [byte_stream_unpacker_plugin](https://github.com/jaca230/byte_stream_unpacker_plugin)                   | Generic unpacker for parsing raw byte streams into structured products. | Abstract usages of ROOT's reflection capabilities       |
| [wfd5_pipeline_plugin](https://github.com/jaca230/wfd5_pipeline_plugin)                                 | Plugin for unpacking and analyzing WFD5 waveform digitizer data.        | Histogramming stages, waveform processing stages, etc.              |

---

## Recommended Starting Points

If you’re new to the framework:

* **For apps** → start with [midas_file_unpacker_app](https://github.com/jaca230/midas_file_unpacker_app).
* **For plugins** → start with [analysis_pipeline_plugin_example](https://github.com/jaca230/analysis_pipeline_plugin_example).

These are the most minimal, well-scoped examples that demonstrate the intended structure.

---