## Goal
Given an attribute (adjective in all our cases) and a set of nouns (3-5 nouns). The goal is to define which noun has this adjective as attribute most likely (e.g. attribute _fast_ is for noun _speed_).

## Solution_1 (based on similarity)
For all nouns in the given set we compute a cosine similarity with the given attribute. The closest noun is considered to have this attribute.
### Results
Correct: **155**/**200** (**77,5**%).

## Solution_2 (perceptron)
### Model_1
Using softmax on output layer.
![](https://github.com/BruchesLena/DataSets/blob/master/model_softmax.png?raw=true)

This model was trained with optimizer _SGD_ (lr=lr=0.001, decay=1e-6, momentum=0.9, nesterov=True) and different loss functions:

- _binary_crossentropy_: loss: **0.4996** - val_loss: **0.5649**, Correct: **42**/**200** (**21**%)
- _categorical_crossentropy_: loss: **0.4953** - val_loss: **0.5684**, Correct: **50**/**200** (**25**%)
- _mean_squared_error_: loss: **0.1621** - val_loss: **0.1891**, Correct: **39**/**200** (**19,5**%)

### Model_2
Using sigmoid function on output layer.
![](https://github.com/BruchesLena/DataSets/blob/master/model_sigmoid.png?raw=true)

This model was trained with optimizer _SGD_ (lr=lr=0.001, decay=1e-6, momentum=0.9, nesterov=True) and _binary_crossentropy_ loss function.

Results: loss: **0.5086** - val_loss: **0.5674**, Correct: **44**/**200** (**22**%)

### Model_3
![](https://github.com/BruchesLena/DataSets/blob/master/model_2layers.png?raw=true)

This model was trained with _binary_crossentropy_ loss function and different optimizers:
- _sgd_(lr=0.001, decay=1e-6, momentum=0.9, nesterov=True): loss: **0.3747** - val_loss: **0.5585**, Correct: **62**/**200** (**31**%)
- _RMSprop_(lr=0.0001): loss: **0.3138** - val_loss: **0.5416**, Correct: **67**/**200** (**33,5**%)

### Model_4
![](https://github.com/BruchesLena/DataSets/blob/master/model_multilayer.png?raw=true)

This model was trained with optimizer _RMSprop_(lr=0.0001) and loss function _binary_crossentropy_.

Results: loss: **0.4409** - val_loss: **0.5659**, Correct: **61**/**200** (**30,5**%)

_All neural networks was trained using [this set](https://raw.githubusercontent.com/BruchesLena/DataSets/master/testSet.txt) and all results (for all methods) were obtained on [validation set](https://raw.githubusercontent.com/BruchesLena/DataSets/master/validationSet.txt)_