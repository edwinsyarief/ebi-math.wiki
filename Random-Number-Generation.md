# Random Number Generation

The **ebi-math** package provides custom random number generation tools that are useful for game logic and simulations, offering both deterministic and weighted selection.

## Rand

The Rand type is a pseudo-random number generator that can be seeded for reproducible results.

### Features

- **Seeding:** `RandomWidthSeed(seed int64)` to create a new generator with a specific seed. `Random()` uses a system-generated seed.
- **Generation:** Methods for generating various types of numbers, including IntRange (for integers up to n), `Float64`, `FloatRange`, and more.
- TODO.

### Usage

```go
package main

import (
	"fmt"
	ebimath "github.com/edwinsyarief/ebi-math"
)

func main() {
	// Create a new deterministic random number generator
	r := ebimath.Random()

	// Generate a random integer between 1 and 100
	randomNumber := r.IntRange(1, 100)
	fmt.Printf("Random number: %d\n", randomNumber)

	// Generate a random float between 0.0 and 10.0
	randomFloat := r.FloatRange(0, 10)
	fmt.Printf("Random float: %f\n", randomFloat)
}
```

## RandPicker

The RandPicker allows for weighted random selection, which is invaluable for scenarios where outcomes should have varying probabilities.

### Features

- **Weighted Selection:** `AddOption` to add an item with a specific weight.
- **Picking:** `Pick` to get a randomly selected item based on its weight.
- TODO.

### Usage

```go
package main

import (
	"fmt"
	ebimath "github.com/edwinsyarief/ebi-math"
)

func main() {
	// Create a random picker for an integer type
	r := ebimath.Random()
	picker := ebimath.RandomPicker[string](r)

	// Add options with different weights
	picker.AddOption("common", 0.7) // 70% chance
	picker.AddOption("uncommon", 0.2) // 20% chance
	picker.AddOption("rare", 0.1) // 10% chance

	// Pick an item based on the weights
	for i := 0; i < 5; i++ {
		fmt.Printf("Picked item: %s\n", picker.Pick())
	}
}
```