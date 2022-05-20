# topology::TopologyAPI::deleteTopology

```c++
bool deleteTopology(const std::string &TopologyID);
```

* It gets the topology with the given ID, and deletes it from memory. This deletion does not invalidate any pointers pointing to this topology.
* It should return `true` upon successful deletion and `false` otherwise.

## Parameters

`TopologyID`
* The ID of the topology that needs to be deleted.

## Return Value

* `true` if the topology was found and deleted successfully, and `false` otherwise.

## Example

```c++
#include <iostream>
#include <API.h>

using namespace std;

int main() {
  topology::TopologyAPI api;
  api.readJSON("topology.json");
  bool ok = api.deleteTopology("top1");
  
  if(ok)
    cout << "The topology was deleted successfully";
  else
    cout << "There is no topology with this ID";
  
  return 0;
}
```

* For the file `topology.json` supplied in the repository, this is the output:

```
The topology was deleted successfully
```
