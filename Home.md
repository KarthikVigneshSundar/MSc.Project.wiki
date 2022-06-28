# Week 1 and 2 progress:

Reviewed the material sent in email, and did some literature review on the latest trends and techniques concerning knowledge graph embeddings.

## Information gathered:

The type of knowledge graph we are concerned with seems to be of KGE type or knowledge graph embeddings. All the KGE generating algorithms seem to fall within three main types: factorizing methods, translation based methods and more recently neural networks. The nodes are entities and each entity can belong to different types. The relation between the entities can also by of different types. The relation between nodes can be 1-1, 1-N, N-1, or N-N.

TransE is a translational model and uses SGD to optimize itself. It's loss function is mainly composed of the difference beween the distances between a fact (non corrupt triplet) and a corrupted triplet. This loss function makes sure the embeddings are placed in such a manner that the related embeddings are close to each other and non related embeddings are not in the vicinity of each other.

There are many boosting algorithms like adaboost, brownboost, etc. Their effectiveness seems to vary based on the problem at hand, for example, adaboost works well with convex functions and struggles with non-convex functions. There is also the popular XGBoost. Boosting combines various weak models together to create a strong model. The weak models need to be, at the very least better than random.

## Existing Literature:

A lot of the recent techniques seem to rely on some type of deep learning or involves creating a new deep learning based algorithm. There also seems to be interest in contextual and temporal based KGEs. There are approaches with hyperbolic embedding techniques. There is also some papers concerning the security and privacy of KGEs.

### Low-Dimensional Hyperbolic Knowledge Graph Embeddings:

Q) What does it aim to solve ?

Ans: It aims to add logical relation in KGEs.

Q) How is it achieved ?

Ans: This paper uses the existing hyperbolic embedding technique and adds hyperbolic isometrics like rotation and reflection to provide logical realtions along with hierarchical relation provided by hyperbolic embedding. It combines the hyperbolic isometrics using hyperbolic attention mechansim.

Q) How well does it perform ?

Ans: It seems to out perform complEX in MRR. It's performance seems to increase in higher dimensional embedding, even when compared to other models. It seems to be focused on grammatical structure. It will perform well with knowledge bases that have hierarchy and logical relations.




