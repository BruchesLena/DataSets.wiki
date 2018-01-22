## Goal
One need to classify a pair of adjectives on scale _min_ - _max_. Example: _slow_ (_min_) - _fast_ (_max_).

## Solution_1 (based on similarity)
First step: collect some pairs of adjectives which correspond to relation  _max_ - _min_:

`antonyms = [('maximum','minimum'), ('rich','poor'), ('good', 'bad'), ('fast', 'slow'), ('long', 'short')]`

...

## Solution_2 (perceptron)
### Model_1
With softmax on output layer.

![](https://github.com/BruchesLena/DataSets/blob/master/gradient_model_softmax.png?raw=true)

This model was trained with optimizer _sgd_(lr=0.001, decay=1e-6, momentum=0.9, nesterov=True) and different loss functions:
- _binary_crossentropy_: loss: **0.1541** - val_loss: **0.4914**, Correct **89**/**99** (**89,8**%)
- _categorical_crossentropy_: loss: **0.1204** - val_loss: **0.4598**, Correct **89**/**99** (**89,8**%)

### Model_2
With sigmoid on output layer

![](https://github.com/BruchesLena/DataSets/blob/master/gradient_model_sigmoid.png?raw=true)

This model was trained with optimizer _sgd_(lr=0.001, decay=1e-6, momentum=0.9, nesterov=True) and loss function _binary_crossentropy_.

Results: loss: **0.1699** - val_loss: **0.4823**, Correct: **91**/**99** (**91,9**%)

_Samples scoring (number of correct samples) is not fair because it was tested on full [data set](https://raw.githubusercontent.com/BruchesLena/DataSets/master/gradientValues.txt), and all networks was trained on the same data._