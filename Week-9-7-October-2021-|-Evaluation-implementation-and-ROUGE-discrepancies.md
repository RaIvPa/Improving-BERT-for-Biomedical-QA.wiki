# Notes
* Evaluator needs to have the following:
  * ROUGE calculation between generated answers and samples in the dataset
  * Choosing the max ROUGE-2 F1 score if there are multiple samples to compare against
  * Averaging all of the max ROUGE scores to generate an overall ROUGE-2 F1 score for the model
* Two types of evaluators
  * Built-in function
  * Manual coding
* Built-in function
  * .get_scores(generated, samples)
  * Generates an overall ROUGE-2 F1 score for the model based on its answers
* Manual coding
  * For each generated answer
    * Calculate respective ROUGE scores between generated and samples
    * Choose the highest ROUGE score and set at the score for the generated answer
  * Output the average of the resulting highest F1 scores
* Currently utilising the manually coded evaluator to ensure that scores are generated in the intended way