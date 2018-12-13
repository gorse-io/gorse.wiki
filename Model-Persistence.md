## Save Model

A model could be saved to disk by calling [Save](https://godoc.org/github.com/zhenghaoz/gorse/core#Save).

```go
// Create model
svd := model.NewSVD(nil)
svd.Fit(train)
// Save the model
if err := Save("svd.m"), svd); err != nil {
	panic(err)
}
```

## Load Model

[Load](https://godoc.org/github.com/zhenghaoz/gorse/core#Load) function loads a model from disk.

```go
svd := model.NewSVD(nil)
if err := Load("svd.m"), &svd); err != nil {
	panic(err)
}
```