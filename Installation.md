## How to install

To use **ebi-math** in your Go project, you need to install the package using the following command:

```shell
go get github.com/edwinsyarief/ebi-math
```

This command will download the **ebi-math** package and its dependencies and install them in your Go module cache.

## Simple usage

Once installed, you can import the package into your Go files and start using its features:

```go
package main

import (
	"fmt"
	ebimath "github.com/edwinsyarief/ebi-math"
)

func main() {
	v := ebimath.V(10, 20)
	fmt.Printf("Created a vector: %v\n", v)
}
```