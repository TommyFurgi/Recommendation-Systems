# Recommendation Systems

Coursework from the **Recommendation Systems** university course. The repository contains Jupyter notebooks and supporting code for six labs that explore different approaches to building and evaluating recommender systems.

## Labs

**[lab1](lab1/) — Market basket analysis**  
Association rules, support, confidence, lift, and basket-based recommendations on grocery transaction data.

**[lab2](lab2/) — Multi-armed bandits**  
Exploration vs. exploitation with ε-greedy, UCB, and Thompson Sampling for online recommendation.

**[lab3](lab3/) — User segmentation**  
User embeddings (Word2Vec), clustering (K-Means), and segment profiling on beer review data.

**[lab4](lab4/) — News recommendations**  
Content-based filtering with TF-IDF, text similarity, user profiles, and click-based evaluation on the MIND dataset.

**[lab5](lab5/) — Group recommendations**  
Collaborative filtering (matrix factorization / SVD) and group aggregation strategies on MovieLens.

**[lab6](lab6/) — Graph-based recommendations**  
Knowledge graph construction and link prediction with PyKEEN (TransE, TransH) on a movie knowledge graph.

## Requirements

- Python 3.10+
- Jupyter Notebook or JupyterLab
- Per-lab dependencies are listed in each notebook (e.g. `more-itertools`, `gensim`, `scikit-learn`, `pykeen`, `torch`)

Optional: create a separate virtual environment per lab, as suggested in the notebooks.
