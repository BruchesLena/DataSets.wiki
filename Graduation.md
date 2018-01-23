## Goal
One need to classify a pair of adjectives on scale _min_ - _max_. Example: _slow_ (_min_) - _fast_ (_max_).

## Solution_1 (based on similarity)
1. Collect some pairs of adjectives which correspond to relation  _max_ - _min_:

`antonyms = [('maximum','minimum'), ('rich','poor'), ('good', 'bad'), ('fast', 'slow'), ('long', 'short')]`

2. Each word from given pair we try to scale in the following way:
* for each word from the pair we get 10 nearest words for relation _maximum_ : _minimum_ as _word_ : ? (for each pair from our antonyms set described above);
* in the set with nearest words we look for the antonym from our pair with the shortest distance value;
* thus for each word from the pair we have distance value for its antonym and assign scaling values:

```python
if distance_word_1 < distance_word_2:
    return [(word1, 1), (word2, 0)]
else:
    return [(word1, 0), (word2, 1)]
```

where _1_ and _0_ are for _maximum_ and _minimum_ respectively.

In case of absent an antonym in the set of nearest words for each word from the pair we do:
* obtain a mean vector for all words in the set of nearest words;
* get a cosine similarity between this mean vector and a word from the given pair;
* assign scaling values:
```python
if similarity_closest_word_1 > similarity_closest_word_2:
    return [(word1, 1), (word2, 0)]
else:
    return [(word1, 0), (word2, 1)]
```
where _1_ and _0_ are for _maximum_ and _minimum_ respectively.

Results: this approach allows to get precision about **63**%.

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

_In all these experiments we used pre-trained vectors [GoogleNews-vectors-negative300](https://drive.google.com/file/d/0B7XkCwpI5KDYNlNUTTlSS21pQmM/edit?usp=sharing)._