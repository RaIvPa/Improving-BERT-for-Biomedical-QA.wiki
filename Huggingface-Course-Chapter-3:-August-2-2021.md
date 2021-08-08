# Notes
* Fine-tuning a model
  * Loading a dataset
    * Datasets can be loaded from the Model Hub as DatasetDict objects
       * Each contain training, validation and testing datasets
       * Each contain identifiers "sentence1", "sentence2", "label", "idx"
       * Integer labels can be used to represent a corresponding string label
    * Other datasets will need to be pre-processed into a similar DatasetDict object that is in a format compatible with the model being used
  * Pre-processing a dataset
    * Sentences 1 and 2 need to be extracted from the dataset
    * After extraction, they need to be tokenised through a tokeniser (typically a tokenisation function with the dataset as a parameter)
  * After pre-processing, the tokenised dataset is sent through the model alongside other things, such as the loss function, padding and truncation options etc.
  * Loss is then plotted to measure the performance of the model