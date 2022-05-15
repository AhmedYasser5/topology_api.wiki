# topology::TopologyAPI::readJSON

```c++
bool readJSON(const std::string &FileName);
```

* It opens the file with the name `FileName` and fetches the topology contents. It then creates a new topology object with the specified contents and prepares it for future searches to be fast.
* It should return `true` upon successful read operation and `false` otherwise.

## Parameters

`FileName`
* The file name from which the JSON topology will be read.

## Return Value

* `true` if the file was read successfully, and `false` for any errors.

#### Possible Errors

1. The file could not be opened.
2. A topology with the same ID exists in the memory.
3. The file has syntax errors.

## Example

```c++
#include <iostream>
#include "API.h"

using namespace std;

int main() {
  topology::TopologyAPI api;
  bool ok = api.readJSON("topology.json");
  
  if(ok)
    cout << "The file was read successfully";
  else
    cout << "An error occured while reading the file";
  
  return 0;
}
```

* For the file `topology.json` supplied in the repository, this is the output:

```
The file was read successfully
```
