## Goal
From a given word embedding for a word in singular form one should get a word embedding for this word in plural form (e.g. _cat_ -> _cats_).

For achieving this goal, we used pre-trained word embeddings on GoogleNews data set (size = 300) and implemented several architectures of NNs for regression task.

## Models
### Model_1
![](https://github.com/BruchesLena/DataSets/blob/master/model1.png?raw=true)

loss: 0.0196 val_loss: 0.0203

### Model_2
![](https://github.com/BruchesLena/DataSets/blob/master/model2.png?raw=true)

This model was trained during 10 epochs; loss: 0.0194 - val_loss: 0.0199

### Model_3
![](https://github.com/BruchesLena/DataSets/blob/master/model3.png?raw=true)

This model was trained during 11 epochs; loss: 0.0275 - val_loss: 0.0289

For all models above: optimizer = Adam(lr=0.01); loss function: "mean_squared_error"

## Results
Model_2 was tested as the best model.

Test procedure: for each output vector we found 10 closest word embeddings (in GoogleNews data set which was descripted above).
 
Test set size = **5000** samples. **3514** samples (**70,2%**) have needed wordform in 10 closest vectors; for **606**  samples (**12%**) needed wordform is the closest one.

Analyzing the errors one can notice that most cases are the wordforms which are rarely used in plural forms (e.g. _moonlight_ - _moonlights_).

Another test: we chose only wordforms which appear in Brown Corpus at least 1 time. Thus test set size = **974** samples. **821** samples (**84,3%**) have needed wordform in 10 closest vectors; for **285** samples (**29,2%**) needed wordform is the closest one.