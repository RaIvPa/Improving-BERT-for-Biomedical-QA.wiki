# Notes

* Results for test batch 1
| Model | Test Data ROUGE-2 F1 | Training Accuracy | Validation Accuracy |
| ----- | -------------------- | ----------------- | ------------------- |
| Linear BERT w/ logits | 0.32935 | 0.502 | 0.411 |
| Linear BERT w/ cosine | 0.34367 | 0.497 | 0.411 |
| Logistic BERT w/ logits | 0.36465 | 0.685 | 0.589 |
| Logistic BERT w/ cosine | 0.34104 | 0.685 | 0.589 |

* Observations
  * Logit approaches produce both the lowest and highest scores in the batch
  * Cosine similarity produces similar scores; perhaps it provides more consistent scores?
  * Logistic approaches have the exact same accuracy scores during the fitting process
    * Linear approaches have near-exact accuracy scores, with only a slight difference in training accuracy
    * Exact same scores might not occur in the further runs of test batch 1 and in runs of all the other test batches
  * Highest score seems to be produced by logistic BERT w/ logits; perhaps the activation and the logits are compatible with each other more than the other combinations?