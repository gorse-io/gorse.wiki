A new model could be implemented easily in `gorse`. A model consists of a struct and several methods.

## Structure

A typical struct of a model is:

```go
type BaseLine struct {
	Base
	UserBias   []float64 // b_u
	ItemBias   []float64 // b_i
	GlobalBias float64   // mu
	reg        float64
	lr         float64
	nEpochs    int
}
```

There are three sections:

- **Base**: [Base](https://godoc.org/github.com/zhenghaoz/gorse/model#Base) provides some infrastructure and should be included by every model. 
- **Persistent Variables**: Persistent variables will be stored when saving the model. Their names start with an uppercase alphabet. Trainable parameters are always persistent variables.
- **Temporary Variables**: Temporary variables will be deprecated when saving the model. Their names start with a lowercase alphabet. Extracted hyperparameters are always temporary variables.

## Methods

### Construtor

The constructor is used to create a model. It receives [hypeparameters](https://godoc.org/github.com/zhenghaoz/gorse/base#Params), creates an empty model and calls `SetParams`. Then, return the pointer.

```go
func NewBaseLine(params Params) *BaseLine {
	baseLine := new(BaseLine)
	baseLine.SetParams(params)
	return baseLine
}
```

### Set Parameters 

`SetParams` is used to set hyperparameters and restore hyperparameters from the map `Params` to temporary variables of the model struct. `Base.SetParams` must be called since there are hidden parameters for the [Base](https://godoc.org/github.com/zhenghaoz/gorse/model#Base) model.

```go
func (baseLine *BaseLine) SetParams(params Params) {
	baseLine.Base.SetParams(params)
	// Setup parameters
	baseLine.reg = baseLine.Params.GetFloat64(Reg, 0.02)
	baseLine.lr = baseLine.Params.GetFloat64(Lr, 0.005)
	baseLine.nEpochs = baseLine.Params.GetInt(NEpochs, 20)
}
```

### Fit

`Fit` trains the model using a given training dataset. [FitOption](https://godoc.org/github.com/zhenghaoz/gorse/base#FitOption) is used to set options of fitting including verbose and multi-thread fitting. [Init](https://godoc.org/github.com/zhenghaoz/gorse/model#Base.Init) must be called first to extract ID sets, fit options, etc.

```go
func (baseLine *BaseLine) Fit(trainSet TrainSet, options ...FitOption) {
	baseLine.Init(trainSet, options)
	// Initialize parameters
	baseLine.UserBias = make([]float64, trainSet.UserCount())
	baseLine.ItemBias = make([]float64, trainSet.ItemCount())
	// Stochastic Gradient Descent
	for epoch := 0; epoch < baseLine.nEpochs; epoch++ {
		for i := 0; i < trainSet.Len(); i++ {
			denseUserId, denseItemId, rating := trainSet.GetDense(i)
			userBias := baseLine.UserBias[denseUserId]
			itemBias := baseLine.ItemBias[denseItemId]
			// Compute gradient
			diff := baseLine.predict(denseUserId, denseItemId) - rating
			gradGlobalBias := diff
			gradUserBias := diff + baseLine.reg*userBias
			gradItemBias := diff + baseLine.reg*itemBias
			// Update parameters
			baseLine.GlobalBias -= baseLine.lr * gradGlobalBias
			baseLine.UserBias[denseUserId] -= baseLine.lr * gradUserBias
			baseLine.ItemBias[denseItemId] -= baseLine.lr * gradItemBias
		}
	}
}
```

### Predict

`Predict` estimates a value for a pair of user and item. The value could be a rating for the rating prediction task, or a ranking score for the item ranking task. The original ID has to be converted to the inner dense ID first.

```go
func (baseLine *BaseLine) Predict(userId, itemId int) float64 {
	denseUserId := baseLine.UserIdSet.ToDenseId(userId)
	denseItemId := baseLine.ItemIdSet.ToDenseId(itemId)
	return baseLine.predict(denseUserId, denseItemId)
}
```