In this page, settings of recommendation models will be discussed.

## Data

There are typically two kinds of available feedbacks from users: **explicit feedback** and **implicit feedback**.

### Explicit Feedback

**For explicit feedback, users give their preferences by ratings**. For example, a user gives 5 stars to a movie he likes and 1 star to a movie that he dislikes. A user's taste could be represented by ratings that he gives.

### Implicit Feedback

**For implicit feedback, only positive feedbacks are collected.** For example, implicit feedback represents that a user watched a movie. However, there is no feedback that represents a user dislikes a movie. It's even worse that implicit feedback couldn't show that the user likes the movie. Implicit feedbacks are naturally noisy but it is the most situations in practice.

## Task

### Rating Prediction

**Given a user and an item, the recommender is required to predict the rating.** It works with explicit feedbacks but might be intractable in practice since there are few explicit feedbacks in the real world.

### Item Ranking

**In this case, a list of items are recommended to a user.** For explicit feedbacks, items could be ranked by their predicted ratings. For implicit feedbacks, item ranking could be done by ranking models. The ranking model could be point-wise (WRMF), pair-wise (BPR) or list-wise (CLiMF).

## Models

There are models implemented in `gorse`:

| Model | Feedback | Task | [Reference](https://github.com/zhenghaoz/gorse#references) |
|-|-|-|-|
| [BaseLine](https://godoc.org/github.com/zhenghaoz/gorse/model#BaseLine) | explicit | prediction | [10] |
| [NMF](https://godoc.org/github.com/zhenghaoz/gorse/model#NMF) | explicit | prediction | [3] |
| [SVD](https://godoc.org/github.com/zhenghaoz/gorse/model#SVD) | explicit | prediction | [10] |
| [SVD++](https://godoc.org/github.com/zhenghaoz/gorse/model#SVDpp) | explicit | prediction | [10] |
| [KNN](https://godoc.org/github.com/zhenghaoz/gorse/model#KNN) | explicit | prediction | [9] |
| [CoClustering](https://godoc.org/github.com/zhenghaoz/gorse/model#CoClustering) | explicit | prediction | [5] |
| [SlopeOne](https://godoc.org/github.com/zhenghaoz/gorse/model#SlopeOne) | explicit | prediction | [4] |
| [ItemPop](https://godoc.org/github.com/zhenghaoz/gorse/model#ItemPop) | implicit | ranking/pointwise | [11] |
| [WRMF](https://godoc.org/github.com/zhenghaoz/gorse/model#WRMF) | implicit | ranking/pointwise | [7] |
| [BPR](https://godoc.org/github.com/zhenghaoz/gorse/model#SVD) | implicit | ranking/pairwise | [11] |

Apparently, these models using implicit feedbacks are more general since explicit feedbacks could be converted to implicit feedbacks and item ranking could be done by rating prediction.