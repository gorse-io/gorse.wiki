## Initialization Tool

```bash
gorse init [data source] [flags]
```
| | Flag | Description |
| -|- |- |
 |    | --driver string |  database driver (default "mysql")|
 | -h| --help          |  help for init|


## Cross Validation Tool

```bash
gorse cv [model] [flags]
```
||Flag|Description|
|-|-|-|
 |    | --csv-header             | load CSV file with header|
 |    | --csv-sep string         | load CSV file with separator (default "\t")|
  |   | --eval-mae              |  evaluate the model by MAE|
 |   | --eval-map              |  evaluate the model by MAP@N|
 |   |  --eval-mrr              |  evaluate the model by MRR@N|
  |   | --eval-ndcg             |  evaluate the model by NDCG@N|
  |   | --eval-precision        |  evaluate the model by Precision@N|
  |   | --eval-recall           |  evaluate the model by Recall@N|
  |   | --eval-rmse             |  evaluate the model by RMSE|
 | -h| --help                  |  help for cv|
 |    | --load-builtin string   |  load data from built-in|
 |    | --load-csv string        | load data from CSV file|
  |  |  --set-alpha float       |  set alpha value, depend on context|
 |    | --set-init-high float   |  set upper bound of uniform initial parameter|
 |    | --set-init-low float     | set lower bound of uniform initial parameter|
 |   |  --set-init-mean float   |  set mean of gaussian initial parameter|
  |   | --set-init-std float    |  set standard deviation of gaussian initial parameter|
 |   |  --set-item-clusters int  | set number of item cluster|
 |    | --set-k string          |  set number of neighbors|
 |    | --set-lr float          |  set learning rate|
 |   |  --set-mink string       |  set least number of neighbors|
 |   |  --set-n-epochs int      |  set number of epochs|
|    |  --set-n-factors int     |  set number of factors|
 |   |  --set-optimizer string  |  set optimizer for optimization (sgd/bpr)|
 |    | --set-random-state int   | set random state (seed)|
 |    | --set-reg float         |  set regularization strength|
 |   |  --set-shrinkage int     |  set shrinkage strength of similarity|
|    |  --set-similarity string  | set similarity metrics|
 |   |  --set-type string       |  set type for KNN|
 |   |  --set-use-bias          |  set use bias|
 |   |  --set-user-based        |  set user based if true. otherwise item based.|
 |   |  --set-user-clusters int  | set number of user cluster|
 |    | --split-fold int         | split data by k fold (default 5)|
  |   | --top int               |  evaluate the model in top N ranking (default 10)|


## Data Import Tool

```bash
gorse data [cmd_data source] [flags]
```

| | Flag | Description |
|-|-|-|
 |    | --driver string             |  database driver (default "mysql")|
|  -h| --help                      |  help for data|
 |    | --import-items-csv string    | import items from CSV file|
 |    | --import-ratings-csv string |  import ratings from CSV file|
 |    | --items-csv-header          |  import items from CSV file with header|
  |   | --items-csv-sep string      |  import items from CSV file with separator (default "\t")|
  |    |--ratings-csv-header        |  import ratings from CSV file with header|
 |    | --ratings-csv-sep string     | import ratings from CSV file with separator (default "\t")|
