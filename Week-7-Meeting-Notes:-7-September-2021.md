# Agenda
* Reporting on "top-3" summarisation implementation
* Reporting on py-ROUGE implementation and scoring between predicted summaries and ideal answers
* Clarifying which logit refers to which label in the "logits" array that the .predict() function produces

# Meeting Notes
* Code is a lot more complex than what was required
  * Diego's suggestion: ![https://imgur.com/a/wyQNBnb](https://imgur.com/a/wyQNBnb)
* Absolute function is not needed, as the negative logits for the "1" label actually reflect that the snippet is NOT suitable for the question given
  * Comparator would need to be changed as well
* It might be a considerable option to freeze the weights of the pre-trained model and simply train the weights of the final layer
  * Current implementation changes the weights of the pre-trained model AND the final layer
* Need to start creating json file submissions that have the "ideal_answer" fields as the model-predicted summaries and submit them to BioASQ

# Action Items
* Create a function that generates json file submissions that have the "ideal_answer" fields as the model-predicted summaries
* Remove absolute functions in the top-n ranking function and change the appropriate comparator/s
* Convert notebook to standalone python and run BERT base model in Gadi