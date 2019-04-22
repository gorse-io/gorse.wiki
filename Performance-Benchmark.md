## Cross-Validation

### MovieLens 100K

- [SVD](https://godoc.org/github.com/zhenghaoz/gorse/model#SVD)

| | Memory | Time | RMSE |
|-|-|-|-|
| [gorse](https://gorse.io/) | **33.9MB** | **13s** | 0.90795 |
| [librec](https://www.librec.net/) | 226.1MB | 14s | 0.90597 |
| [Surprise](http://surpriselib.com/) | 83.4MB | 1m12s | 0.90720 |

### MovieLens 1M

- [SVD](https://godoc.org/github.com/zhenghaoz/gorse/model#SVD)

| | Memory | Time | RMSE |
|-|-|-|-|
| [gorse](https://gorse.io/) | **260.5MB** | 3m17s | 0.84272 |
| [librec](https://www.librec.net/) | 1.3GB | **3m10s** | 0.84309 |
| [Surprise](http://surpriselib.com/) | 597.6MB | 16m8s | 0.84300 |