## Goal
Given an attribute (adjective in all our cases) and a set of nouns (3-5 nouns). The goal is to define which noun has this adjective as attribute most likely (e.g. attribute _fast_ is for noun _speed_).

## Solution_1 (based on similarity)
For all nouns in the given set we compute a cosine similarity with the given attribute. The closest noun is considered to have this attribute.
### Results
Correct: **155**/**200** (**77,5**%).

## Solution_2 (perceptron)
...