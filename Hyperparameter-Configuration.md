## Build the first model for your dataset

Obviously, to optimize your model, you need to code a basic model that works with the dataset.
In samples, there are working code of two simple DNN models:
 *  [_Multi-Layer Perceptron_ (or _Fully Connected Networks_)](https://github.com/snu-adsl/DEEP-BO/blob/master/samples/kin8nm_mlp_keras.py) 
 * [_LeNet_](https://github.com/snu-adsl/DEEP-BO/blob/master/samples/mnist_lenet1_keras.py) 

Each of these models is often used for regression and classification problem.
If you have successfully installed the prerequisite packages, each code should run without any problems.
You should precede this kind of sanity check with the model code to be optimized.



## Design hyperparameter configuration

You should choose the hyperparameters and describe the type of each hyperparameter.
When you have made the model work, you have already selected the hyperparameters and their default values.
So you knew what the type of each hyperparameter is.
Because Python is a dynamic typing language, the type of parameter is cast by its value. 
It is a significant feature of interpretation languages, however, it can be harmful that implicit casting, especially, invalid interpretation of values in a JSON representation, causes unexpected behavior of the code. Therefore, schema information of hyperparameters is required. 

The key to optimizing hyperparameters is to predict the range and distribution of each value to include hyperparameter vectors that are expected to have optimal.
Even though It is much easier than selecting specific values of the vector by hand, it also requires some prior knowledge for the selected model and dataset.
Training DNNs typically require architecture parameters, optimization parameters, and regularization parameters.
Each of these has a very different type and valid range.

DEEP-BO defines a JSON document schema with hyperparameter settings to explicitly describe valid hyperparameters.
Here is an example code of hyperparameter configuration. You can find the configuration document of samples under [**/hp_conf/**](https://github.com/snu-adsl/DEEP-BO/tree/master/hp_conf) directory.

```json
{
  "dataset": "dataset name",
  "model": "model name",
  "config": { 
    "max_epoch": 100 
  },

  "hyperparams": {
    "discrete_param": {
      "type": "int",
      "value_type": "discrete",
      "range": [1, 100]
    },
    "preordered_param": {
      "type": "int",
      "value_type": "preordered",
      "range": [16, 32, 64, 128, 256]
    },
    "continuous_param": {
      "type": "float",
      "value_type": "continuous",
      "range": [0.1, 1.0]
    },
    "exponential_continuous_param": {
      "type": "float",
      "value_type": "continuous",
      "range": [-5.0, -1.0],
      "power_of": 10
    },
    "categorical_param": {
       "type": "str",
       "value_type": "categorical",
       "range": [
           "category1",
           "category2",
           "category3"
       ]
    }
  }
}
```
This configuration document should be described in well-formed JSON. (Its validation can be done in https://jsonlint.com/)
There are four top-level attributes: _"dataset"_, _"model"_, _"configuration"_, _"hyperparams"_. 

The first two are mandatory and descriptive. DEEP-BO uses this information for the purpose of saving the results.

The _"config"_ attribute is optional and used for configuration of special parameters which related to optimization performance such as max number of epochs. For example, set up the valid number of training epochs (here, we noted as _"max_epoch"_)  is critical to find an asymptotic performance within the given resource.   
This may contain other related parameters.
 
The _"hyperparams"_ is the heart of this configuration. You should describe the chosen hyperparameters as its value. 

Each hyperparameter configuration has three mandatory attributes: **"type"**, **"value_type"**, **"range"**. 
 * **"type"** is to describe the type of parameter and its value should be stringified one of Python's built-in types (e.g. **"int"**, **"float"**, **"str"**). 
 * **"value_type"** is to set the characteristics of hyperparameter. 
One of **"discrete"**, **"continuous"**, **"preordered"**, **"categorical"** is possible. 
**"preordered"** is used for defining a preset of discrete values.
 * **"range"** has a list value. At least two or more elements are existed in this list. The details will be described below. 

First, you can add discrete parameters like _"discrete_param"_ here. The type of the discrete parameter is usually an integer. **"range"** list should contain only two elements: _The first element_ is **the minimum value**, and _the last element_ is **the maximum value**. DEEP-BO selects some discrete value of this range. 
To select a predefined value, such as a grid search, define it as _"preordered_param"_.
You can list the values in the list of **"range"** when you define the **"value_type"** as **"preordered"**.

Next, you can describe continuous hyperparameters such as in the above _"continuous_param"_. The type of continuous parameter is usually a floating point.
Unlike the discrete variable, the number of cases in which a value can be selected from a single real variable is infinite, so it is independent of the range. Therefore, this type of hyperparameter is much harder to tune than others. 
To find a valid value on the log scale, combine **"power_of"** with **"range"**. In this case, the value of **"range"** is the exponent of the value of **"power_of"**.
DEEP-BO selects the value of "range" on the linear scale and converts it to log scale.
This is very useful for setting optimization parameters such as _"learning rate"_.

You can also specify categorical variables like _"categorical_param"_. Note that the element type of **"range"** should be same of **"type"** here.

Finally, this configuration will be saved with *.json file under the hyperparameter configuration directory(**/hp_conf/**). 
The name of the file is used as an identification string in a run configuration which will be described later section.

