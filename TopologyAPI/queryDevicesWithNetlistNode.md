# topology::TopologyAPI::queryDevicesWithNetlistNode

```c++
std::vector<std::shared_ptr<topology::Device>>
    queryDevicesWithNetlistNode(
        const std::string &TopologyID, 
        const std::string &NetlistNodeID) const;
```

* It gets all devices in memory belonging to the topology whose ID is `TopologyID` and whose netlist contains at least one net node with `NetlistNodeID` ID, and returns a pointer to each one. Those devices can be edited if needed, and all edits will be mirrored to the devices stored in memory.
* It is safe corresponding to memory leaks, so you do not need to free the allocated space.
* Note that if the `topology::TopologyAPI` object was deleted, the pointer would still point to valid devices. Also, using `topology::TopologyAPI::deleteTopology` does not invalidate the pointer's data.

## Parameters

`TopologyID`
* The ID of the topology whose devices are queried.

`NetlistNodeID`
* The ID of the net node that is queried. All devices that has at least one connection to this node will be returned.

## Return Value

* A `std::vector` containing `std::shared_ptr` pointers pointing to devices that are currently stored in memory under the topology whose ID is `TopologyID`. Those devices should also have at least one net node named `NetlistNodeID`.

## Example

```c++
#include <iostream>
#include "API.h"

using namespace std;

int main() {
  topology::TopologyAPI api;
  api.readJSON("topology.json");
  auto devs = api.queryDevicesWithNetlistNode("top1", "n1");
  
  cout << devs.size() << " devices are stored in topology \"top1\" holding at least one net node with ID \"n1\"";
  
  return 0;
}
```

* For the file `topology.json` supplied in the repository, this is the output:

```
2 devices are stored in topology "top1" holding at least one net node with ID "n1"
```
