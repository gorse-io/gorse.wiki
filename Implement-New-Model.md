New model could be implemented easily in `gorse`. A model is consisted of a struct and several methods.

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

- **Base**: 
- **Persistent Variables**:
- **Temporary Variables**:

## Methods

### Construtor

```go
func NewBaseLine(params Params) *BaseLine {
	baseLine := new(BaseLine)
	baseLine.SetParams(params)
	return baseLine
}
```

### Set Parameters 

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

```go
func (baseLine *BaseLine) Predict(userId, itemId int) float64 {
	denseUserId := baseLine.UserIdSet.ToDenseId(userId)
	denseItemId := baseLine.ItemIdSet.ToDenseId(itemId)
	return baseLine.predict(denseUserId, denseItemId)
}
```