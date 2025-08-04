# Vector

The `Vector` package provides a robust 2D vector type (`Vector`) for geometric calculations. It is fundamental for managing positions, velocities, accelerations, and directions in a 2D space.

## Features

The Vector type includes methods for a wide range of common vector operations:

- **Arithmetic:** `Add`, `Sub`, `Mul` (scalar multiplication), `Div` (scalar division)
- **Magnitude & Normalization:** `Length`, `LengthSquared`, `Normalized`
- **Direction & Rotation:** `Rotate`, `Angle`
- **Dot Product:** `Dot`
- **Linear Interpolation:** `Lerp`
- `TODO`.

## Usage

You can create a new `vector` and perform operations on it as follows:
```go
package main

import (
	"fmt"

	ebimath "github.com/edwinsyarief/ebi-math"
)

func main() {
	// Create a new vector using the helper function
	v1 := ebimath.V(3.0, 4.0)

	// Add another vector
	v2 := ebimath.V(1.0, 2.0)
	v3 := v1.Add(v2)
	fmt.Printf("v1 + v2 = %v\n", v3) // Output: v1 + v2 = (4, 6)

	// Calculate the length (magnitude)
	length := v1.Length()
	fmt.Printf("Length of v1: %f\n", length) // Output: Length of v1: 5.000000

	// Normalize the vector
	normalizedV1 := v1.Normalized()
	fmt.Printf("Normalized v1: %v\n", normalizedV1)
}
```