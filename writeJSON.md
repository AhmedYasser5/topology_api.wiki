# topology::TopologyAPI::writeJSON

```c++
bool writeJSON(const std::string &TopologyID) const;
```

* It opens the file with the name "`TopologyID`.json" if the topology's ID exists in memory, and prints the topology's contents.
* It should return `true` upon successful write operation and `false` otherwise.

## Parameters

`TopologyID`
* The ID of the topology whose contents are needed to be written to hard disk.

## Return Value

* `true` if the file was written successfully, and `false` for any errors.

#### Possible Errors

1. The could not be opened or created.
2. There is no topology holding this ID.

## Example

```c++
#include <iostream>
#include "API.h"

using namespace std;

int main() {
  topology::TopologyAPI api;
  api.readJSON("topology.json");
  bool ok = api.writeJSON("top1");
  
  if(ok)
    cout << "The topology was written successfully";
  else
    cout << "An error occured while writing the topology";
  
  return 0;
}
```

* For the file `topology.json` supplied in the repository, this is the output:

```
The topology was written successfully
```

