# Meeting Agenda
* Reporting on F1 results for test batches
  * Discussing how I found the right scores
* Reporting on project proposal for Gadi
* Asking about keeping my data in oe7 Gadi project directory for the sake of convenience
* Asking about whether I should still ask for F1 scores from BioASQ

# Meeting Notes
* The results that were being evaluated before were the validation results, explaining the discrepancies between the ROUGE score produced and that which were displayed in the BioASQ Oracle
* Gadi project should be accepted quickly due to its low resource requirements
* Data can be kept in oe7 directory
* No need for F1 scores from BioASQ due to the ROUGE evaluator now providing the same results that BioASQ would

# Action Items
* Continue with the project proposal process and obtain the new project in Gadi
* Perform experiments on the rest of the models for test batch 1 in oe7 project in the meantime

# Reflection
One thing I learned this week was to re-read my code periodically, especially during the transition into a new stage in the development process. During this week, I was confused as to why the ROUGE evaluator was not giving me the same results for the test data as the BioASQ Oracle. I realised that I made the mistake of applying it onto the validation data instead of the test batches, and that the evaluator provided the same results as the Oracle when I did apply it on the test batches. The reason I did not realise this bug was because I did not re-read my code after passing a certain stage in my development process, the stage where I transitioned from testing the ROUGE evaluator to applying it to the test data. Had I re-read the code, I would have noticed that I was using code that was outdated. Realising this and applying the ROUGE evaluator to the test batches instead would have saved time and confusion on my part.
