[ref_decision_tree](https://www.joinquant.com/post/94eddb867b449c5f60e98e7285da9ce3?f=stydy&m=math)

## steps of constructing a decision tree

1. find the most proper feature
2. find the most proper value in the feature

## Drawbacks of using decision tree

1. features need to be irrelevant, decision tree can only deal with one feature a time
2. can be overfitting

## Decision Tree Algorithm

1. Entropy

Least questions need to be asked when introduced a feature, this feature should be the best.

2. Entropy Ratio

If a feature value varies (nearly every instance has a value), this feature will introduce most entropy but most depth of tree, also overfitting.
So we need to count the entropy of distinguishing this feature as well.

3. Gini impurity

more various a feature is, more it's gini impurity is. gini impurity can show the complexity of clarifying a question.
