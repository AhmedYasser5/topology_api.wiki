# topology::Device::print

```c++
virtual void print(ostream &s, int spaces = 0) const;
```

* It prints the contents of the device indented by `spaces` spaces.

## Parameters

`s`
* The output stream that the object will be printed to.

`spaces`
* The indentation needed.

## Return Value

* There is no return value.

## Example

```c++
#include <iostream>
#include <Device.h>

using namespace std;

int main() {
  topology::Device dev("resistor");
  dev.id = "res";
  dev.netlist.emplace_back("n1", "vdd");
  dev.netlist.emplace_back("n2", "gnd");
  dev.properties.emplace_back("resistance", vector<pair<string, string>>());
  dev.properties.back().second.emplace_back("value", "100");

  dev.print(cout);

  return 0;
}
```

* This should be the output:

```
{
  "type": "resistor",
  "id": "res",
  "resistance": {
    "value": 100
  },
  "netlist": {
    "n1": "vdd",
    "n2": "gnd"
  }
}
```
