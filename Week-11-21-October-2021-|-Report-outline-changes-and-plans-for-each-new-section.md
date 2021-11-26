# Notes
* Report outline changes
  * Adding "Changes to project" section
  * Moving "Measurements" section under the Method chapter
  * Adding "Overall Results" section under the Results chapter
  * Adding "Model Hyperparameters" section under the Results chapter
* Adding "Changes to project" section
  * Includes description of changes in project
    * Changes in QA approaches
      * Changing QA approaches to logistic and linear paired with logits and cosine similarity scores
    * Changes To Models
      * Changing models to BERT, BioBERT, ClinicalBERT and ConvBERT
    * Changes To Computational Services Used
      * Changing from Colab to Gadi
    * Changes To Datasets Used For Evaluation\
      * Removing SQuAD from the intended datasets for evaluation
  * Moving "Measurements" section under the Method chapter
    * Loss functions for activations
    * Logits and cosine similarity scores
  * Adding "Overall Results" section under the Results chapter
    * Bar chart
      * BioASQ benchmark (average of the highest F1 scores in the test batches within the BioASQ results)
      * Highest scores produced by each model
  * Adding "Model Hyperparameters" section under the Results chapter
    * Scheduler parameters
    * Fitting function parameters