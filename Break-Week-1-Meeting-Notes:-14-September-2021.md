# Agenda
* Reporting on the json file creation implementation
  * Asking about whether "dumping" the data is acceptable for submission
* Talking about differences between the results of different versions of the code
  * Taking out the absolute functions and changing the loss function to mean squared error seemed to slightly improve results


# Meeting Notes
* Need to fill in the test data json file to submit to BioASQ for scoring
  * Exact answers need to be either an empty string or "yes" for yes/no questions
  * Ideal answers are filled in with the predicted summaries
* "indent" parameter in json.dump() can be used for readability
* Validation loss and accuracy are more important than training loss and accuracy
* Task and time management advice
  * Focus on the task at hand and set a specific amount of tasks per day
    * Ignore the rest of the tasks that are not for that day
  * 43 folders
    * Folder of tasks for each day, for each week, for each month


# Action items
* Modify json function to fit the test data json submissions
* Submit json submission as soon as possible
* Report results of 8-epoch training to Diego
* Implement logistic/linear interchangeable head
* Run BERT base model on Gadi
* Integrate 43 folders method into task organisation