# Notes
* Highest F1 score is BERT with logistic regression and logits
* Lowest F1 score is BioBERT with logistic regression and logits
  * Perhaps differences in the weights caused BioBERT to be less compatible with this specific approach?
* Most F1 scores range between 0.32 and 0.34
* Training accuracy scores seem to be consistent for the different activations
  * Linear activation's range is around 0.4 to 0.5
  * Logistic activation's range is around 0.6 to 0.7
* Validation accuracy range for all combinations are around 0.4 to 0.6 with logistic/sigmoid activation typically having the higher validation accuracy, except with the BioBERT and ConvBERT models, which have one linear-based combination each that are in the higher limit of around ~0.5
* Overall observations
  * Logistic approaches perform well, specifically with logits instead of cosine similarity scores
  * Linear approaches typically have lesser results, with occasional results matching those of logistic approaches
  * Cosine similarity score approaches seem to have more consistent results between activations and models compared to logits, but logits seem to have higher maximum F1 scores (and lower minimum F1 scores) than that of cosine similarity
* Further tests with test batches 2 to 5 simply need to have the proper directory paths for the different test batch json files within Gadi
  * All other factors, such as different activations, different models and so on, have been implemented