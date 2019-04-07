## Preparation

## Configuration

### Model

|Value|Model|
|-|-|
|svd|[SVD](https://godoc.org/github.com/zhenghaoz/gorse/model#SVD)|
|knn|[KNN](https://godoc.org/github.com/zhenghaoz/gorse/model#KNN)|
|slope_one|[SlopeOne](https://godoc.org/github.com/zhenghaoz/gorse/model#SlopeOne)|
|co_clustering|[CoClustering](https://godoc.org/github.com/zhenghaoz/gorse/model#CoClustering)|
|nmf|[NMF](https://godoc.org/github.com/zhenghaoz/gorse/model#NMF)|
|wrmf|[WRMF](https://godoc.org/github.com/zhenghaoz/gorse/model#WRMF)|
|svd++|[SVD++](https://godoc.org/github.com/zhenghaoz/gorse/model#SVDpp)|


### Hyperparameters

| Key | Hyperparameter | Type| Description |
| - | - | - | - |
| lr | Lr | float64 | learning rate |
| reg | Reg | float64 | regularization strength |
| n_epochs | NEpochs | int | number of epochs |
| n_factors | NFactors | int | number of factors |
| random_state | RandomState | int | random state (seed) |
| use_bias | UseBias | bool | use bias |
| init_mean | InitMean | float64 | mean of gaussian initial parameter |
| init_std | InitStdDev | float64 | standard deviation of gaussian initial parameter |
| init_low | InitLow | float64 | lower bound of uniform initial parameter |
| init_high | InitHigh | float64 | upper bound of uniform initial parameter |
| n_user_clusters | NUserClusters | int | number of user cluster |
| n_item_clusters | NItemClusters | int | number of item cluster |
| type | Type | string | type for KNN |
| user_based | UserBased | bool | user based if true. otherwise item based. |
| similarity | Similarity | string | similarity metrics |
| k | K | int | number of neighbors |
| min_k | MinK | int | least number of neighbors |
| optimizer | Optimizer | string | optimizer for optimization (SGD/ALS/BPR) |
| shrinkage | Shrinkage | int | shrinkage strength of similarity |
| alpha | Alpha | float64 | alpha value, depend on context |

### Similarity

|Value|Similarity|
|-|-|
|pearson|[PearsonSimilarity](https://godoc.org/github.com/zhenghaoz/gorse/base#PearsonSimilarity)|
|cosine|[CosineSimilarity](https://godoc.org/github.com/zhenghaoz/gorse/base#CosineSimilarity)|
|msd|[MSDSimilarity](https://godoc.org/github.com/zhenghaoz/gorse/base#MSDSimilarity)|

## Start