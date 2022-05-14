# topology::readJSON()

```
bool readJSON(const string &FileName);
```

* It opens the file with the name `FileName` and fetches the topology contents. It then creates a new topology object with the specified contents and prepares it for future searches to be fast.
* It should return `true` upon successful completion and `false` otherwise.

## Parameters

```
FileName
```
    The name of the file to read JSON topology from.

## Return Value

* `true` if the file is read successfully, and `false` for any errors.

## Example

```
#include <iostream>
#include "API.h"

using namespace std;

int main(){
  TopologyAPI api;
  bool ok = topology::readJSON("topology.json");
  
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
