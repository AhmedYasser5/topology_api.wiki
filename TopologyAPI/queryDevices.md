# topology::TopologyAPI::queryDevices

```c++
std::vector<std::shared_ptr<topology::Device>>
    queryDevices(const std::string &TopologyID) const;
```

* It gets all devices in memory belonging to the topology whose ID is `TopologyID`, and returns a pointer to each one. Those devices can be edited if needed, and all edits will be mirrored to the devices stored in memory.
* It is safe corresponding to memory leaks, so you do not need to free the allocated space.
* Note that if the `topology::TopologyAPI` object was deleted, the pointer would still point to valid devices. Also, using `topology::TopologyAPI::deleteTopology` does not invalidate the pointer's data.

## Parameters

`TopologyID`
* The ID of the topology whose devices are queried.

## Return Value

* A `std::vector` containing `std::shared_ptr` pointers pointing to devices that are currently stored in memory under the topology whose ID is `TopologyID`.

## Example

```c++
#include <iostream>
#include <API.h>

using namespace std;

int main() {
  topology::TopologyAPI api;
  api.readJSON("topology.json");
  auto devs = api.queryDevices("top1");
  
  cout << devs.size() << " devices are stored in topology \"top1\"";
  
  return 0;
}
```

* For the file `topology.json` supplied in the repository, this is the output:

```
2 devices are stored in topology "top1"
```
