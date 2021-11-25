# Notes
* Issues
  * Transform function
  * Cosine similarity calculation
* Transform function
  * After reading the documentation of Huggingface models, found that their configuration attribute "output_hidden_states" does not actually just output the final hidden state
    * Outputs all the hidden states from each encoder layer in the model as a list
    * Explains the incompatible shape error message produced
  * Found that the first hidden state in the list is the output from the final layer
  * Implementing using the first element only
    * Success after changing the cosine similarity loss layer
* Cosine similarity calculation
  * Found that the Dot layer allows L2-normalization of samples along the dot product axis before taking the dot product
    * Calculates the cosine similarity between two inputs
  * Replaced cosine similarity loss implementation with Dot layer with normalization
* Test run succeeded; snippets were ranked similarly to the logit approach