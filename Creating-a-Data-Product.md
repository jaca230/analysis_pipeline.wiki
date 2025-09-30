
# Creating a Data Product

Data products are the fundamental unit of data exchange in the pipeline. They wrap a ROOT `TObject` and provide metadata (name, tags) plus thread-safe access.

## Steps to Create a Data Product

1. **Inherit from `TObject` (or a subclass)**
   Your data product must derive (directly or indirectly) from `TObject` to integrate with ROOT reflection and serialization.

2. **Optionally inherit from a project-specific base**
   If you’re building unpacker products, inherit from the experiment’s `DataProduct` base class (if available).

3. **Define members and interface**
   Keep the class a thin container of values; avoid embedding logic that belongs in a Stage.

4. **Add ROOT dictionary support**

   * Add `ClassDefOverride(MyDataProduct, 1)` in the header.
   * Add `ClassImp(MyDataProduct)` in the source.
   * Register it in the plugin’s `LinkDef.h`.

## Example

```cpp
#ifndef CHANNEL_INTEGRAL_H
#define CHANNEL_INTEGRAL_H

#include "unpacker/common/data_products/DataProduct.hh"
#include <cstdint>
#include <string>

namespace dataProducts {

class ChannelIntegral : public DataProduct {
public:
    ChannelIntegral() = default;
    ChannelIntegral(uint64_t channel, double integral);
    ~ChannelIntegral() override = default;

    void Show() const override;
    std::string String() const;

    uint64_t channel_num = 0;
    double integral_value = 0.0;

    ClassDefOverride(ChannelIntegral, 1);
};

} // namespace dataProducts
#endif
```

---


