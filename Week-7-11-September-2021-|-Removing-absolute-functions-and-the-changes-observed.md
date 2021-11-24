# Notes

* Removing absolute functions requires changing the comparators
  * Need to change the inequality signs from < to >, due to the mistaken assumption that the negative nature of the logits for the "1" label did not reflect anything
  * They actually reflect that the snippet is NOT suitable for the question given
* Results
  * With absolute functions in snippet ranking function
    * F1 score = 0.17
  * Without absolute functions in snippet ranking function
    * F1 score = 0.20

# Future Notes
* Further results
  * Without absolute functions in snippet ranking function, using Mean Squared Error loss function due to learning that BERT base model had a linear head
    * F1 score = 0.21