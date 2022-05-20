# topology::Topology::print

```c++
virtual void print(std::ostream &s, int spaces = 0) const;
```

* It prints the contents of the topology indented by `spaces` spaces.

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
#include <Topology.h>

using namespace std;

int main() {
  topology::Topology top("top_ex");

  top.print(cout);

  return 0;
}
```

* This should be the output:

```
{
  "id": "top_ex"
}
```
