# topology::TopologyAPI::queryTopologies

```c++
std::vector<std::shared_ptr<topology::Topology>>
    queryTopologies() const;
```

* It gets all topologies stored in memory and returns a pointer to each one. Those topologies can be edited if needed, and all edits will be mirrored to the topologies stored in memory.
* It is safe corresponding to memory leaks, so you do not need to free the allocated space.
* Note that if the `topology::TopologyAPI` object was deleted, the pointer would still point to valid topologies. Also, using `topology::TopologyAPI::deleteTopology` does not invalidate the pointer's data.

## Parameters

* No pararmeters should be passed.

## Return Value

* A `std::vector` containing `std::shared_ptr` pointers pointing to topologies that are currently stored in memory.

## Example

```c++
#include <iostream>
#include <API.h>

using namespace std;

int main() {
  topology::TopologyAPI api;
  api.readJSON("topology.json");
  auto tops = api.queryTopologies();

  cout << tops.size() << " topology is currently in memory";
  
  return 0;
}
```

* For the file `topology.json` supplied in the repository, this is the output:

```
1 topology is currently in memory
```
