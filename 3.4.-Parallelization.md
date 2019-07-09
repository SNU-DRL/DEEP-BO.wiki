## Parallel BO with diversification 

For scalable parallel HPO, the hyperparameter optimization algorithm itself also can be a node like hpo_node.py.

We also introduce the name node which manages the shared history and associated parallel workers.

In this manner, we can scale up Bayesian Optimization as described in the paper.

(Details will be updated soon) 
