# Creating a Data Product

Data products are the fundamental unit of data exchange in the pipeline. They wrap a ROOT `TObject` and can be managed, serialized, and exchanged across stages.

---

## Steps to Create a Data Product

1. **Inherit from `TObject`**
   Your data product must derive (directly or indirectly) from `TObject` to integrate with ROOT reflection and serialization.

2. **Optionally inherit from a project-specific base**
   If you’re building unpacker products, inherit from the experiment’s `DataProduct` base class (if available).

3. **Define members and interface**
   Keep the class a thin container of values; avoid embedding logic that belongs in a Stage.

4. **Add ROOT dictionary support**

   * Add `ClassDefOverride(MyDataProduct, 1)` in the header.
   * Add `ClassImp(MyDataProduct)` in the source.
   * Register it in the plugin’s `LinkDef.h`.

---

## Example Header

```cpp
#ifndef CHANNEL_INTEGRAL_H
#define CHANNEL_INTEGRAL_H

#include <TObject.h>
#include <cstdint>
#include <string>

namespace dataProducts {

class ChannelIntegral : public TObject {
public:
    ChannelIntegral() = default;
    ChannelIntegral(uint64_t channel, double integral);

    ~ChannelIntegral() = default;  // TObject's destructor is not virtual

    void Show() const override;
    std::string String() const;

    uint64_t channel_num = 0;
    double integral_value = 0.0;

    ClassDefOverride(ChannelIntegral, 1);
};

} // namespace dataProducts

#endif // CHANNEL_INTEGRAL_H
```

---

## Example Source

```cpp
#include "analysis_pipeline/hdsoc/data_products/channel_integral.h"
#include <iostream>
#include <sstream>

using namespace dataProducts;

ClassImp(ChannelIntegral)

ChannelIntegral::ChannelIntegral(uint64_t channel, double integral)
    : channel_num(channel), integral_value(integral) {}

void ChannelIntegral::Show() const {
    std::cout << String() << std::endl;
}

std::string ChannelIntegral::String() const {
    std::ostringstream oss;
    oss << "ChannelIntegral { channel = " << channel_num
        << ", integral = " << integral_value << " }";
    return oss.str();
}
```

---

## LinkDef.h Entry

```cpp
#ifdef __CINT__
#pragma link off all globals;
#pragma link off all classes;
#pragma link off all functions;

#pragma link C++ class dataProducts::ChannelIntegral+;

#endif
```

---


