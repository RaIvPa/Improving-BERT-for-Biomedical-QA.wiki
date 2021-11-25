# Notes

* Knowledge is that base model has sigmoid activation by default
  * Will attempt to perform preliminary experiments on it before changing its activation to linear
  * Loss function is Sparse Categorical Cross-entropy
* Performing prelim experiment with sigmoid activation seems to produce good accuracy; only with training data
  * ~0.70 accuracy
  * Downside: ~0.60 loss
* Changing to linear activation; only with training data
  * Change seems to lower accuracy and raise loss beyond 1 (error?)
  * Loss function is Mean Squared Error
  * Accuracy is ~0.50; inferior compared to the sigmoid activation results
* Determining the issue for linear activation
  * Checking the classifier of the model
    * Documentation says that the classifier is a linear layer
    * Error in knowledge that the activation was actually sigmoid?
* Determining how to change the activation to sigmoid
  * Attempting to change activation of classifier to sigmoid
    * Cannot find classifier within model that matches to documentation
  * Attempting to create a new classifier
    * Causes errors during the fitting process
    * New classifier might not be compatible with the fitting function
* Reverting back to old code and testing the ROUGE code
  * ROUGE code seems to provide low results for the code; code may need improvement