# Notes

* from_pretrained() function seems to obtain whatever model I choose from Huggingface as long as I have its model name
* Not sure as to how to change the activations just yet, but I will determine the architecture in the future
* Unsure as to whether or not I need to use TFAutoModel or TFAutoModelForSequenceClassification
   * TFAutoModelForSequenceClassification was what was used in the tutorial, so I might use that for now
* Dataset csv needs to have:
  * "question", "snippet" as columns
  * Might need to ask Diego if there are more required
* Questions can be repeated to link each snippet to it, as opposed to "grouping" snippets under one question
* json and csv library code needs to be implemented first before anything else
* csv file needs to be writable, while json file must NOT be so