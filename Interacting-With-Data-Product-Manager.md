# Interacting with the Data Product Manager

The `PipelineDataProductManager` is the shared store where stages put and retrieve data products.
It enforces **thread safety** by requiring you to acquire a lock before accessing a product.

---

## Core Concepts

* **PipelineDataProduct**
  Wraps a ROOT `TObject` plus:

  * Name & tags
  * Reflection helpers
  * JSON serialization

* **Locks (RAII wrappers)**

  * `PipelineDataProductReadLock` → **const access only**

    * Uses `std::shared_lock` internally
    * Multiple readers can hold it simultaneously
  * `PipelineDataProductWriteLock` → **mutable access**

    * Uses `std::unique_lock` internally
    * Only one writer allowed, excludes all readers

Both behave like smart pointers with `->`, `*`, and `get()`.
Locks are automatically released when they go out of scope.

---

## Adding a Product

Stages **produce** data products using `addOrUpdate`:

```cpp
#include "analysis_pipeline/core/data/pipeline_data_product_manager.h"
#include <TParameter.h>

void RandomDataGeneratorStage::Process() {
    double randomValue = dist_(rng_);
    auto param = std::make_unique<TParameter<double>>(productName_.c_str(), randomValue);

    auto product = std::make_unique<PipelineDataProduct>();
    product->setName(productName_);
    product->setObject(std::move(param));
    product->addTag("random");

    getDataProductManager()->addOrUpdate(productName_, std::move(product));
}
```

---

## Reading a Product (Read Lock)

Read locks give you a **const view** of a product.
You cannot mutate the object through a read lock.

```cpp
auto& dpm = pipeline.getDataProductManager();

if (dpm.hasProduct("random_values")) {
    auto lock = dpm.checkoutRead("random_values");
    const TObject* obj = lock->getObject(); // const only
    obj->Print();
}
```

---

## Updating a Product (Write Lock)

Write locks give you **mutable access**.
Use only when you need to modify the object in-place.

```cpp
if (dpm.hasProduct("my_histogram")) {
    auto lock = dpm.checkoutWrite("my_histogram");
    auto* hist = dynamic_cast<TH1D*>(lock->get()->getObject());
    if (hist) hist->Fill(3.14);  // safe modification
}
```

---

## Working with Multiple Products

Locks can be acquired atomically for several products at once.
The manager sorts names internally to avoid deadlocks.

```cpp
auto locks = dpm.checkoutReadMultiple({"random_values", "other_product"});
for (auto& l : locks) {
    std::cout << l->getName() << " (" << l->getClassName() << ")\n";
}
```

---

## Serializing All Products

Dump the full content of the manager as JSON:

```cpp
auto jsonData = dpm.serializeAll();
std::cout << jsonData.dump(2) << std::endl;
```

Internally uses ROOT’s `TBufferJSON`.

---

## Tagging Products

Tags let you group and manage products:

```cpp
// Add tags when creating the product
product->addTag("histogram");
product->addTag("persistent");

// Query
auto names = dpm.getNamesWithTag("histogram");

// Selective removal
dpm.removeByTag("temporary");
dpm.removeExcludingTag("persistent");
```

---

## Clearing Between Iterations

When running multiple events, you usually want to clear:

```cpp
// Remove everything
dpm.clear();

// Or keep only products with a tag
std::set<std::string> keepTags = {"histogram"};
dpm.removeExcludingTags(keepTags);
```

---

## Common Gotchas

* **Don’t mutate under a read lock**
A `PipelineDataProductReadLock` is const by design.
Casting away const and modifying is unsafe and breaks thread safety.

* **Locks must stay in scope**
The lock object controls access. If it goes out of scope, the lock is released.
Never return raw pointers to the product that outlive the lock.

* **Don’t hold locks too long**
Locks block other threads. Keep critical sections short — copy what you need, then release.

* **Null products**
`getObject()` may return `nullptr` if the product was empty. Always check before using.

* **Replacing products clears previous state**
`addOrUpdate` overwrites the old product under the same name. If you need to preserve history, use unique names or append to a collection.

---
