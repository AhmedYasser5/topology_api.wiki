A device is a class that can be created using only its `type`. It inherits all attributes of [`class Topology`](http://github.com/AhmedYasser5/topology_api/wiki/Topology), like `id` and `components`, so they can be defined later after creating the object. It has its own attributes too, like `netlist` and `properties`.

The class contains some functions to print the object's contents -other than those from [`class Topology`](http://github.com/AhmedYasser5/topology_api/wiki/Topology)- like the ones listed to the right that start with **print**.

## Variables

`type`
* This represents the type of the device (e.g. resistor, capacitor, ...).

`netlist`
* This represents the different nets connected to this device and to which pins they are connected.

`properties`
* This represents the properties of the device (e.g. resistance, capacitance, ...).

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
