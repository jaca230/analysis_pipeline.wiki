# Creating a Stage

Stages are processing units. They may consume one or more data products, perform computation, and produce new products.

---

## Steps to Create a Stage

1. **Inherit from `BaseStage`**
   This provides the lifecycle hooks (`Init`, `OnInit`, `Process`) and access to the `PipelineDataProductManager`.

2. **Override key methods**

   * `OnInit()` — read parameters from `parameters_` and do any other one-time initialization (e.g., read a config file).
   * `Process()` — implement the main logic.
   * `Name()` — return the class name as a string identifier.

3. **Access products via the manager**
   Use `checkoutRead` / `checkoutWrite` for safe concurrent access to shared `PipelineDataProduct`s.

4. **Register the class in `LinkDef.h`**
   Ensure ROOT can dynamically instantiate it via its dictionary system.

---

## Example Header

```cpp
#ifndef CONSTANT_VALUE_STAGE_H
#define CONSTANT_VALUE_STAGE_H

#include "analysis_pipeline/core/stages/base_stage.h"
#include <string>

/**
 * @class ConstantValueStage
 * @brief A simple stage that produces a constant numeric value wrapped in a TParameter.
 */
class ConstantValueStage : public BaseStage {
public:
    ConstantValueStage();
    ~ConstantValueStage() override = default;

    void Process() override;
    std::string Name() const override { return "ConstantValueStage"; }

protected:
    void OnInit() override;

private:
    std::string productName_;
    double value_ = 42.0;

    ClassDefOverride(ConstantValueStage, 1);
};

#endif // CONSTANT_VALUE_STAGE_H
```

---

## Example Source

```cpp
#include "analysis_pipeline/example_plugin/stages/examples/constant_value_stage.h"

#include <TParameter.h>
#include <spdlog/spdlog.h>
#include "analysis_pipeline/core/data/pipeline_data_product.h"

ClassImp(ConstantValueStage)

ConstantValueStage::ConstantValueStage() = default;

void ConstantValueStage::OnInit() {
    // Read parameters from configuration JSON
    productName_ = parameters_.value("product_name", "constant_value");
    value_ = parameters_.value("value", 42.0);

    spdlog::debug("[{}] Initialized with name='{}', value={}",
                  Name(), productName_, value_);
}

void ConstantValueStage::Process() {
    // Create a ROOT TParameter to hold the constant value
    auto param = std::make_unique<TParameter<double>>(productName_.c_str(), value_);

    // Wrap it in a PipelineDataProduct
    auto pdp = std::make_unique<PipelineDataProduct>();
    pdp->setName(productName_);
    pdp->setObject(std::move(param));
    pdp->addTag("constant_value_data");
    pdp->addTag("built_by_constant_value_stage");

    // Publish it into the manager
    getDataProductManager()->addOrUpdate(productName_, std::move(pdp));

    spdlog::debug("[{}] Produced constant value {} for '{}'",
                  Name(), value_, productName_);
}
```

---

## Example LinkDef.h

```cpp
#ifdef __CINT__
#pragma link off all globals;
#pragma link off all classes;
#pragma link off all functions;

#pragma link C++ class ConstantValueStage+;

#endif
```

---

This `ConstantValueStage` demonstrates the minimal pattern for implementing a new stage:

* It reads config parameters.
* It creates a ROOT object (`TParameter<double>`).
* It wraps it in a `PipelineDataProduct`.
* It publishes it back to the pipeline.

---
