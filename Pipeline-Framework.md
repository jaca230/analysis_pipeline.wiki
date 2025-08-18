# Stages

## Standard Stage

## Input Stage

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

