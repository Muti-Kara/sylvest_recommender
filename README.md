# ToGather recommender

The recommendation service of ToGather, a map-based social app first named Sylvest.

It is a FastAPI service that reads from PostgreSQL and keeps relations in Redis.

- **Content-based:** users are compared by who they follow and by their profile data, posts by their text and metadata. Older posts score lower.
- **Collaborative:** users are clustered by the posts they interact with, using PCA and k-means. This part was an experiment.

The rest of the project is described in [sylvest_backend](https://github.com/Muti-Kara/sylvest_backend). This code is no longer maintained.
