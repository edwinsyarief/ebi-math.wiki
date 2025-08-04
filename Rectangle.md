# Rectangle

The `Rectangle` type is designed to simplify operations on 2D rectangular areas. It supports various checks, including those for rotated rectangles.

## Features

- **Containment & Intersection:** `Contains`, `Intersects`
- **Position and Size:** `Position`, `Size`
- **Rotated Rectangles:** Functions to handle rectangles that are not axis-aligned.
- TODO.

## Usage

```go
package main

import (
	"fmt"
	ebimath "github.com/edwinsyarief/ebi-math"
)

func main() {
	// Create a rectangle at (0, 0) with width 10 and height 20
	r1 := ebimath.R(0, 0, 10, 20)
	fmt.Printf("Rectangle 1: %v\n", r1)

	// Check if a point is contained within the rectangle
	p := ebimath.V(5, 5)
	if r1.Contains(p) {
		fmt.Printf("Point %v is inside Rectangle 1\n", p)
	}

	// Create a second rectangle and check for intersection
	r2 := ebimath.R(5, 15, 10, 20)
	intersect := r1.Intersect(r2)
	fmt.Printf("Intersection of r1 and r2: %v\n", intersect)
}
```
