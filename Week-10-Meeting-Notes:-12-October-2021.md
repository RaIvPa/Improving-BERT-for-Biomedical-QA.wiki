# Meeting Agenda
* Reporting on Gadi installations
* Reporting on ROUGE evaluator implementation and the similarity of scores produced
* Reporting on the implementation of BioBERT with different activation functions
  * Asking about the method of implementing model's BERT layer into BERT baseline sequence classification model
* Discussing epoch/loss plots and the number of epochs to experiment with
  * Are numerous epochs even necessary?
* Discussing change in plans regarding the models to be experimented on
  * Lessening the number of models to test on from 6 to 4, focusing purely on the biomedical variants and the BERT base model
* Discussing due dates of thesis report and presentation

# Meeting Notes
* Use the intended py-rouge function for rouge-2 scoring, as opposed to the make-shift function that I made
  * Ensures repeatability and integrity of the evaluation
* Using models in the TFAutoModelFromSequenceClassification.from_pretrained() function puts the models in the BERT sequence classification architecture
* Epoch plots are not necessary at this stage
  * Hyperparameter experimentation is not a part of the project's scope
* 4 models might be better than 6, for time constraint purposes
  * Models are changed to BERT, BioBERT, ClinicalBERT and ConvBERT
  * ConvBERT for a drastically different architecture to that of the other models


# Action Items
* Change ROUGE evaluator to only use the built-in function
  * Remove surrounding original code and use function on all generated answers
* Change model download to the TFAutoModelFromSequenceClassification.from_pretrained() function

# Reflection

While I had thought that the initial ROUGE evaluator code was correct, Diego pointed out that it may not be reproducible, as the code was not simple or modularised enough that a new viewer will be able to understand it quickly. Furthermore, after some consideration, I realised that my implementation might not even be producing accurate results, as I've been attaining suspiciously high results. In any case, I've learned that original code might be redundant or even inaccurate compared to the in-built functions within libraries. However, that isn't to say that adding original code on top of a function is inherently bad. Instead, it means that I should consider which implementation is most repeatable, simple and accurate in all instances of software development.

Another instance this week where I seemed to have jumped to creating my own code instead of first considering any possible existing functions was with the pre_trained function. I had taken the BioBERT model and tried to find ways that I could add a classifier to it, add an activation component to its architecture and other different types of modifications. I had thought that I already tried the pre_trained function for the sequence classification Huggingface architecture and that it didn't work, so I tried to create my own way to create a means of changing the activation involved with the model and wasted a lot of time. After realising that I hadn't actually tried using the pre_trained function for the sequence classification architecture and saw that it actually provided what I needed, I learned that sometimes, modifying pre-existing architecture through original code can be redundant and that I should first determine if there is already an existing solution that can be used before creating my own implementation. I also need to record in real-time the things that I have already attempted so that I don't waste time doing things that might be fruitless.