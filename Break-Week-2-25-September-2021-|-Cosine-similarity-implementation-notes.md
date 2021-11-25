# Notes

* Recycling code from the snippet ranker
* Changing the logit comparators to cosine similarity score comparators
  * Requires two new additions to the code
    * Function to transform question and snippets to embeddings
    * Cosine similarity calculation between two input embeddings
* Transform function
  * Implementing tokenizer
  * Implementing the sending of tokenized strings into trained model
* Cosine similarity calculation
  * Using cosine similarity loss layer to compare snippets
* Issues raised
  * Transform function
    * Shape of tensor outputted from the model does not seem to be compatible with the cosine similarity layer
      * Model is likely not outputting the right embedding
  * Cosine similarity calculation
    * Layer does not seem to take in any inputs; likely supposed to be used in fitting function
* Research ongoing to resolve issues