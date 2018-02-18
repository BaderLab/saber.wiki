## Computing the performance metrics

The performance of the classifier in terms of precision, recall, and F1-score are computed on the hold-out set at the end of each epoch during k-fold cross validation.

Specifically, at the end of each epoch the current model is used for inference on the entire test set. The predictions are flattened into a single sequence and binarized (all word tokens with a class label are considered 'positive' and all those without are considered 'negative'). Then the precision, recall and f1 score as computed as expected.
