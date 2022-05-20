A topology can be created using only an `id`. After that, any topologies can be added to the current topology as components.

However, `components` variable was not created for that purpose. `components` is used to hold other objects that are derived from `class Topology`. An example for that is [`class Device`](http://github.com/AhmedYasser5/topology_api/wiki/Device) mentioned later on.

The class contains some functions to print the object's contents like the ones listed to the right that start with **print**.

## Variables

`id`
* This represents the id of the topology.

`components`
* This represents the components of the topology. An example is provided in the [Example section](#example) below.

## Example

```c++
#include <iostream>
#include <Topology.h>
#include <Device.h>
#include <memory>

using namespace std;

int main() {
  topology::Topology top("top_ex");

  shared_ptr<topology::Device> dev(new topology::Device("resistor"));
  dev->id = "res";
  dev->netlist.emplace_back("n1", "vdd");
  dev->netlist.emplace_back("n2", "gnd");
  dev->properties.emplace_back("resistance", vector<pair<string, string>>());
  dev->properties.back().second.emplace_back("value", "100");

  top.components.emplace_back(dev);

  top.print(cout);

  return 0;
}
```

* This should be the output:

```
{
  "id": "top_ex",
  "components": [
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
  ]
}
```
