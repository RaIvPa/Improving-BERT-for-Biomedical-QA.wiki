# Notes

* Scheduler's train steps seem to determine the amount of "steps" per epoch
  * Determines how long the fitting process would go for
  * Epoch number also determines the overall duration of the fitting process
* Batch size should stay at 8, just to be safe
  * Different batch sizes don't seem to affect the training process positively at the moment
  * Changing the batch sizes to something that isn't a multiple of 4 causes an error message
* Need to remember that the binary cross-entropy loss function does not work for sigmoid activation due to the classifier predicting two classes instead of just one
  * The outcome of a snippet being an answer
  * The outcome of a snippet not being an answer
* MeanSquaredError loss function seems to work well for linear activation; no need to change
* Accuracy metric is a bit confusing in the sense that I don't know how to implement it for evaluation of the models
  * Ideas
    * Determining the differences between predicted answers and the provided ideal answers in the dataset
    * Not using the 8b dataset and using another one instead of evaluate
    * Using a different metric; something related to ROUGE-2
      * Need to check if ROUGE-2 is correct