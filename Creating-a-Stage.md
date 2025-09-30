# Creating a Stage

Stages are processing units. They may consume one or more data products, perform computation, and produce new products.

## Steps to Create a Stage

1. **Inherit from `BaseStage`**
   This provides the lifecycle hooks (`Init`, `OnInit`, `Process`) and access to the `PipelineDataProductManager`.

2. **Override key methods**

   * `OnInit()` — read parameters from `parameters_` and do any other one time initialization (ex. read in file).
   * `Process()` — implement the main logic.
   * `Name()` — return the class name as a string.

3. **Access products via the manager**
   Use `checkoutRead` / `checkoutWrite` for safe concurrent access.

4. **Register the class in `LinkDef.h`**
   Ensure ROOT can dynamically instantiate it.

## Example

```cpp
#ifndef CONSTANT_VALUE_STAGE_H
#define CONSTANT_VALUE_STAGE_H

#include "analysis_pipeline/core/stages/base_stage.h"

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

#endif
```