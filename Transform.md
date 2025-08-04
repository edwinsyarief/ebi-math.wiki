# Transform

The `Transform` component provides a powerful way to manage complex 2D transformations, such as `position`, `scale`, and `rotation`. It is especially useful for building scene graphs or hierarchical object relationships in games.

## Features
- **Position, Scale, and Rotation:** Get and set methods for `Position`, `Scale`, and `Rotation`.
- **Matrix Operations:** `Matrix` and `InvMatrix` to retrieve the transformation matrix and its inverse.
- **Composition:** Methods for combining transforms, making it easy to create parent-child relationships.
- TODO.

## Usage

```go
package main

import (
	"fmt"
	"math"
	ebimath "github.com/edwinsyarief/ebi-math"
)

func main() {
	// Create a new transform
	t := ebimath.T()

	// Set its position and rotation
	t.SetPosition(ebimath.V(10, 10))
	t.SetRotation(math.Pi / 4) // 45 degrees

	// Get the transformation matrix
	matrix := t.Matrix()
	fmt.Printf("Transformation Matrix:\n%v\n", matrix)

	// You can also apply this transform to a vector or another object
	point := ebimath.V(1, 0)
	transformedPoint := point.Apply(matrix)
	fmt.Printf("Transformed point: %v\n", transformedPoint)
}
```