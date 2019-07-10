# DEEP-BO Guide

## Welcome!

We are delighted to introduce DEEP-BO, an automatic hyperparameter optimization framework.
We hope DEEP-BO will be helpful to optimize your DNN model.

This guide is organized as thus:

## Table of Contents

* [[1. Introduction]]
* [[2. Preparation]]
  * [[2.1. Hyperparameter Configuration]]
  * [[2.2. Evaluation Task]]
* [[3. Run DEEP-BO]]
  * [[3.1. Run Configuration]]
  * [[3.2. Runner Interface]]
  * [[3.3. Web Interface]]
  * [[3.4. Parallelization]]
* [[4. Report]]
  * 4.1. Optimization Result
  * 4.2. Visualization
* [[5. Trouble Shootings]]
  * 5.1. Debugging Errors
  * 5.2. Networking Issues


If you are new to DEEP-BO, we recommend reading an overview in Chapter 1.
This guide does not describe the backgrounds regarding DNNs or hyperparameter optimization. If you are not familiar with these topics, read [deep learning book](http://www.deeplearningbook.org/) or [our paper](https://arxiv.org/abs/1905.09680) first.

When your model is prepared and wants to be optimized, start to read Chapter 2.
In this chapter, you can learn how to design the hyperparameter configuration of your model, and to make to train your model independently.

When your preparation is successfully finished, read Chapter 3 to optimize the hyperparameters of yours.
In **Run Configuration** section, the parameters of DEEP-BO to support various system configurations are described. 
Here you can learn how to configure it for your system.
It is recommended that you run DEEP-BO in single processor mode for the first time (See **Runner Interface**).
In this simple system configuration, it is a good idea to check for errors in advance. 
This reduces the possibility of fatal errors that can occur during long-term parallel execution.
The section **Web Interface** describes the communication mechanism through the REST API.
Refer to the **Parallelization** section to configure a parallel BO system consist of many training processors.

(TO BE ADDED)


## NOTICE
*Sorry, some chapters are under construction.*
*We are working hard to finish soon.* 


## Acknowledgements

(SPECIAL THANKS TO BE UPDATED)

This work was supported by the National Research Foundation of Korea (NRF) grant funded by the Korea government(MSIT).