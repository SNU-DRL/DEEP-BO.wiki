Lately, Bayesian Optimization (BO) is often used for tuning hyperparameters of expensive function. 
Tuning DNN hyperparameters with the large dataset tend to be also treated like this.  
In this case, Increasing training speed may require a special computational device(such as GPU) or software(such as _tensorflow_, _pytorch_).

For practical use of deep learning, meeting these prerequisites are critical to reproduce a scientific result.
Unfortunately, Python, the most famous language of data science, was not good to manage version control. 
Especially, born to be open sourced, this language had been divided into version 2 and 3 due to broken backward compatibility. 
Therefore, many deep learning practitioners suffer to build an open source project made on Python which depends on many other packages.    

DEEP-BO is designed to isolate the evaluation of expensive function. 
Therefore, you can run your model under different run environment using virtualization (such as _virtualenv_).
Thanks to the micro-service architecture, this task becomes a daemon process which is independent to BO process.
   

## Define target function under optimization

BEEP-BO provides very simple decorator API (**@eval_task**) to make a function daemonized and also provides result gathering API through **ws.apis** module.  
Here is a example code:

```python

import time

from ws.apis import *

@eval_task
def target_function(config, **kwargs):
    start_time = time.time()

    # training model with config
    cur_epoch, cur_loss = train_model(config)

    run_time = time.time() - start_time
    update_current_loss(cur_epoch, cur_loss, run_time)
    

``` 

Decorating with **@eval_task** denotes this function will be invoked by DEEP-BO. 
There are two key assumptions for function with **@eval_task**:
 * The first argument is a dictionary type which has hyperparameter key-value pairs. The keys in the first argument are the same as the ones of _"hyperparams"_ in the hyperparameter configuration.
 * kwargs is also a dictionary type but is used to be optional. _"max_iters"_, _"iter_unit"_, _"job_id"_ attributes are in kwargs to indicate max iterations for training, iteration unit (such as epoch), and job ID, respectively.   

DEEP-BO always try to minimize the loss of function. You make sure to call **"update_current_loss"** API after evaluation to report the response.
While training DNN, this API can be invoked per epoch or iteration.  
In this case, early termination rule can be applied by learning curve information. 



## Task Validation

TBD