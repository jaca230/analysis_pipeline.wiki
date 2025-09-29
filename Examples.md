<html>
<body>
<!--StartFragment--><html><head></head><body><p>Here’s a full <strong>Examples</strong> wiki page draft you can drop in:</p>
<hr>
<h1>Examples</h1>
<p>This page collects example applications and plugins built with the <code inline="">analysis_pipeline</code> framework. They serve as references for building your own apps, writing plugins, or integrating unpackers.</p>
<hr>
<h2>Example Applications</h2>
<p>These repositories show how to assemble and run complete pipelines as standalone executables.</p>

Name | Description | Learning Focus
-- | -- | --
zmq_publisher | Publishes ROOT pipeline data products over ZeroMQ for online/remote monitoring. | External I/O integration, ZeroMQ bridge
midas_file_unpacker_app | Command-line app to unpack MIDAS .mid or .mid.lz4 files into ROOT TTrees using pipeline stages. | Full end-to-end app, configuration-driven unpacking
midas_file_nearline_app | Skeleton nearline processing app (no analysis logic yet). | Project scaffolding, starting point for nearline workflows


<hr>
<h2>Recommended Starting Points</h2>
<p>If you’re new to the framework:</p>
<ul>
<li>
<p><strong>For apps</strong> → start with <a href="https://github.com/jaca230/midas_file_unpacker_app">midas_file_unpacker_app</a>.</p>
</li>
<li>
<p><strong>For plugins</strong> → start with <a href="https://github.com/jaca230/analysis_pipeline_plugin_example">analysis_pipeline_plugin_example</a>.</p>
</li>
</ul>
<p>These are the most minimal, well-scoped examples that demonstrate the intended structure.</p>
<hr>
<h2>Contributing Examples</h2>
<p>If you build an application or plugin with <code inline="">analysis_pipeline</code> and want it featured here, please open a pull request against this wiki page with a link and short description.</p>
<hr>
<p>Do you also want me to add a <strong>diagram</strong> at the top of this page showing “Apps ← use → Plugins ← provide → Stages/DataProducts” so readers can see how these fit together?</p></body></html><!--EndFragment-->
</body>
</html>Here’s a full **Examples** wiki page draft you can drop in:

---

# Examples

This page collects example applications and plugins built with the `analysis_pipeline` framework. They serve as references for building your own apps, writing plugins, or integrating unpackers.

---

## Example Applications

These repositories show how to assemble and run complete pipelines as standalone executables.

| Name                                                                          | Description                                                                                         | Learning Focus                                             |
| ----------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- | ---------------------------------------------------------- |
| [[zmq_publisher](https://github.com/PIONEER-Experiment/zmq_publisher)](https://github.com/PIONEER-Experiment/zmq_publisher)          | Publishes ROOT pipeline data products over ZeroMQ for online/remote monitoring.                     | External I/O integration, ZeroMQ bridge                    |
| [[midas_file_unpacker_app](https://github.com/jaca230/midas_file_unpacker_app)](https://github.com/jaca230/midas_file_unpacker_app) | Command-line app to unpack MIDAS `.mid` or `.mid.lz4` files into ROOT TTrees using pipeline stages. | Full end-to-end app, configuration-driven unpacking        |
| [[midas_file_nearline_app](https://github.com/jaca230/midas_file_nearline_app)](https://github.com/jaca230/midas_file_nearline_app) | Skeleton nearline processing app (no analysis logic yet).                                           | Project scaffolding, starting point for nearline workflows |

---

## Example Plugins

Plugins extend the pipeline with new stages and/or data products. Each repository is a standalone CMake project that can be built and installed, then loaded at runtime via `plugins.json`.

| Name                                                                                                    | Description                                                             | Learning Focus                           |
| ------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------- | ---------------------------------------- |
| [[analysis_pipeline_plugin_example](https://github.com/jaca230/analysis_pipeline_plugin_example)](https://github.com/jaca230/analysis_pipeline_plugin_example)         | Minimal example plugin with a simple stage.                             | Best starting point for writing a plugin |
| [[unpacker_data_products_core](https://github.com/jaca230/unpacker_data_products_core)](https://github.com/jaca230/unpacker_data_products_core)                   | Defines core unpacker data products.                                    | Data product definitions                 |
| [[unpacker_stages_core](https://github.com/jaca230/unpacker_stages_core)](https://github.com/jaca230/unpacker_stages_core)                                 | Core stages for unpacking raw data.                                     | Base unpacking stages                    |
| [[unpacker_data_products_nalu](https://github.com/jaca230/unpacker_data_products_nalu)](https://github.com/jaca230/unpacker_data_products_nalu)                   | Data products specific to the NALU digitizer.                           | Hardware-specific data structures        |
| [[unpacker_stages_nalu](https://github.com/jaca230/unpacker_stages_nalu)](https://github.com/jaca230/unpacker_stages_nalu)                                 | Stages for processing NALU digitizer data.                              | Specialized unpacking logic              |
| [[midas_event_unpacker_plugin](https://github.com/jaca230/midas_event_unpacker_plugin)](https://github.com/jaca230/midas_event_unpacker_plugin)                   | Plugin for unpacking MIDAS events into pipeline products.               | MIDAS integration                        |
| [[sbfoster_midas_event_unpacker_plugin](https://github.com/jaca230/sbfoster_midas_event_unpacker_plugin)](https://github.com/jaca230/sbfoster_midas_event_unpacker_plugin) | Variant of MIDAS unpacker plugin with alternative unpacking logic.      | Custom unpacker implementation           |
| [[HDSoC_pipeline_plugin](https://github.com/jaca230/HDSoC_pipeline_plugin)](https://github.com/jaca230/HDSoC_pipeline_plugin)                               | Stages for handling HDSoC digitizer board data.                         | Hardware-specific plugin                 |
| [[byte_stream_unpacker_plugin](https://github.com/jaca230/byte_stream_unpacker_plugin)](https://github.com/jaca230/byte_stream_unpacker_plugin)                   | Generic unpacker for parsing raw byte streams into structured products. | Byte-level parsing and conversion        |
| [[wfd5_pipeline_plugin](https://github.com/jaca230/wfd5_pipeline_plugin)](https://github.com/jaca230/wfd5_pipeline_plugin)                                 | Plugin for unpacking and analyzing WFD5 waveform digitizer data.        | Waveform processing stages               |

---

## Recommended Starting Points

If you’re new to the framework:

* **For apps** → start with [[midas_file_unpacker_app](https://github.com/jaca230/midas_file_unpacker_app)](https://github.com/jaca230/midas_file_unpacker_app).
* **For plugins** → start with [[analysis_pipeline_plugin_example](https://github.com/jaca230/analysis_pipeline_plugin_example)](https://github.com/jaca230/analysis_pipeline_plugin_example).

These are the most minimal, well-scoped examples that demonstrate the intended structure.

---

## Contributing Examples

If you build an application or plugin with `analysis_pipeline` and want it featured here, please open a pull request against this wiki page with a link and short description.

---

Do you also want me to add a **diagram** at the top of this page showing “Apps ← use → Plugins ← provide → Stages/DataProducts” so readers can see how these fit together?