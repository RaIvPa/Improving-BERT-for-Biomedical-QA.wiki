# Notes

* Attempting to implement validation dataset
  * Using 250 questions after the training data questions
  * Initial test shows that I was accidentally adding the last question of the training data as the first question of the validation data
* Adding implementation of validation data tokenization
* Running the code seems to cause errors in the fitting function
  * An error comes up relating to the shape of a certain pair of tensors
* Attempting to determine the shapes of both the training and validation datasets when tokenized
  * Seems to be no difference in the shape attribute of either tensors
* Replacing the training input ids with the whole training dataset for the x parameter of the fitting function
  * Fitting function runs, but the epochs are not progressing
* Checking the shape of the tensors again
  * Whole training dataset is the same size as the whole validation dataset, which might have stopped the errors
  * Still unsure why the epochs are not progressing
* Reverting the x parameter of the fitting function back to the training input ids and restarting the runtime
  * Fitting function works and results are produced
  * Resulting ROUGE-2 F1 score is 0.15