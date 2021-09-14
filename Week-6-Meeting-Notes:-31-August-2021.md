# Agenda
* Reporting on linear and logistic regression training implementation
  * Showing results from initial runs
  * Asking about my linear regression training implementation
* Reporting on validation dataset implementation
* Reporting on ROUGE metric and predictions implementation
* Reporting on issues I had integrating validation data into the fitting process
* Asking about using tensorflow.keras.losses.MeanSquaredError for linear regression training

# Meeting Notes
* Using BERT pre-trained base model from Huggingface actually involves a linear activation layer, as opposed to the initially assumed sigmoid activation layer
  * May need to use the model from the AutoModel instead of the TFAutoModel
* Further datasets that need to be included in the experimentation process is the test dataset of the 8b task in BioASQ
  * validation_split can also be used for easier validation set generation in the fitting process
* Current ROUGE library being used may be different to that of the original PERL ROUGE implementation
  * May mean that it is inaccurate or different to the results in BioASQ


# Action Items
* Implement "top-3" snippet summarisation using the predictions
* Implement ROUGE score testing on the generated summaries
  * Take ideal answers from the training data and score using them
* Remove implementation of current ROUGE library and implement py-ROUGE library to increase the accuracy of the ROUGE score to that of the original ROUGE implementation
* Implement cosine similarity snippet ranking
* Implement logistic/linear head on model
* Try using Gadi to run jobs


# Reflection
It's quite interesting that the BERT base model from the TFAutoModelForSequenceClassification has a linear activation layer, as opposed to a sigmoid one. This means that the loss function I've been using, sparse categorical cross-entropy, was an unsuitable or sub-par loss function for the various experiments I've performed so far, as it is more appropriate for sigmoid activation layers. Does this mean that the results would improve if I were to use a more suitable loss function, such as mean squared error? I'd have to see. 

Speaking of changing certain factors of the experimentation process, I wonder how I would be able to determine which hyperparameters would need to be changed in what way in order to create an improvement in the ROUGE scores of the model predictions. As far as I've seen, one hyperparameter that largely influences the end result's scores is the number of epochs that the model goes through during the fitting process. Perhaps changing the batch size to a larger amount would also improve the scores. I remember Diego showing me a curve that I can plot regarding the relationship between the epoch number and the loss at each epoch. I can use that to determine the epoch number at which the loss starts to increase again and not let the fitting go past that point.

I didn't realise that there were different implementations of the ROUGE metric. It was quite helpful for Diego to inform me. It turns out that Huggingface's ROUGE metric was a wrapper of the Google Research reimplementation of the ROUGE metric, which presumably means that there are some changes to the implementation from the original, in turn making it different to the BioASQ ROUGE standard metric.

Overall, there's still a lot of additions to add in the code and more organisation needed if I am to complete this project within the projected timeline. However, I do think that I'm not too far off from getting started on experimenting on the different BERT variants.