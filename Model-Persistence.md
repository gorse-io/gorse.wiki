## Save Model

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

```go
svd := model.NewSVD(nil)
if err := Load("svd.m"), &svd); err != nil {
	t.Fatal(err)
}
```