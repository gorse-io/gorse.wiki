The `gorse` package tries to provide components for building a recommender system with Go. Let's get started with a simple example:

```go
package main

import (
	"fmt"
	"github.com/zhenghaoz/gorse/core"
	"github.com/zhenghaoz/gorse/model"
)

func main() {
	// Load dataset
	data := core.LoadDataFromBuiltIn("ml-100k")
	// Split dataset
	train, test := core.Split(data, 0.2, nil)
	// Create model
	svd := model.NewSVD(nil)
	// Fit model
	svd.Fit(train)
	// Evaluate model
	fmt.Printf("RMSE = %.5f\n", core.RMSE(svd, test))
	// Predict a rating
	fmt.Printf("Predict(4,8) = %.5f\n", svd.Predict(4, 8))
}

```

The simple example has almost included all key components in the `gorse` package. They are

- **Dataset**

`core.LoadDataFromBuiltIn("ml-100k")` loads the built-in MovieLens 100K dataset. There are several built-in datasets providede by `gorse` for testing purpose. We can load our own data from a CSV file by `core.LoadDataFromCSV`.

- Models

- Training

- Evaluate

- Predict