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

#### Dataset

`data := core.LoadDataFromBuiltIn("ml-100k")` 

[LoadDataFromBuiltIn](https://godoc.org/github.com/zhenghaoz/gorse/core#LoadDataFromBuiltIn) loads the built-in MovieLens 100K dataset. There are several built-in datasets providede by `gorse` for testing purpose. We can load our own data from a CSV file by [LoadDataFromCSV](https://godoc.org/github.com/zhenghaoz/gorse/core#LoadDataFromCSV).

`train, test := core.Split(data, 0.2, nil)`

[Split](https://godoc.org/github.com/zhenghaoz/gorse/core#Split) splits the dataset to a training dataset (80%) and a test dataset (20%), and the random seed is not set. A more complex split could be achieved by [Splitter](https://godoc.org/github.com/zhenghaoz/gorse/core#Splitter).

#### Models

`svd := model.NewSVD(nil)`

[NewSVD](https://godoc.org/github.com/zhenghaoz/gorse/model#NewSVD) creates an SVD model and default hyper-parameters are used. All models could be found in the [model](https://godoc.org/github.com/zhenghaoz/gorse/model) package.

#### Training

`svd.Fit(train)`

#### Evaluate

`core.RMSE(svd, test)`

#### Predict

`svd.Predict(4, 8)`