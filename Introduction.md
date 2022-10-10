Welcome to the recsys wiki!

Content from [Eugene Yan](https://eugeneyan.com/writing/real-time-recommendations/)

Most modern recommenders have two key components: candidate generation and ranking.

Candidate generation is a fast—but coarse—approach to get (hundreds of) item candidates from millions of items. We trade off precision for efficiency to reduce the search space (e.g., from 100 million to 1,000 candidates, a 99.999% reduction). This is usually done via metadata-based filters (e.g., category, brand) or k-nearest neighbors.

Ranking is a slower—but more precise—approach to sort and select top recommendation candidates. We have leeway to include features that might not have been feasible in the candidate generation step. Such features include user persona (e.g., demographics, price propensity), item metadata (e.g., attributes, engagement statistics), cross features (e.g., interaction between each feature pair), and media embeddings.

Ranking can be framed as either a classification or learning to rank problem. As a classification problem, we can score candidates based on probability of click or purchase. Logistic regression with crossed features is simple to implement and a difficult baseline to beat. Decision trees are also commonly used. As a learning to rank problem, commonly used algorithms include [LambdaMart](https://www.microsoft.com/en-us/research/publication/ranking-boosting-and-model-adaptation/), [XGBoost](https://arxiv.org/abs/1603.02754), and [LightGBM](https://papers.nips.cc/paper/2017/hash/6449f44a102fde848669bdd9eb6b76fa-Abstract.html). Neural networks are also gaining adoption, thanks to [gains in model efficiency](https://eugeneyan.com/writing/notes-from-sparkai-summit-application-agnostic/#scaling-up-deep-learning-by-scaling-down-24th-june) via distillation, pruning, quantization, etc.