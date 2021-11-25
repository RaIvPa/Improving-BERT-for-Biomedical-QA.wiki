# Notes

* BioBERT still has not been able to work properly when implementing a classifier
* Ideas
  * Taking the attention layers/weights of BioBERT and putting them into the BERT layer of the BERT base model architecture
  * Using a pooling layer for the classifier instead of dense
  * Making a new model to re-order the layers in the right manner
* Taking the attention layers/weights of BioBERT and putting them into the BERT layer of the BERT base model architecture
  * Produces error message when fitting
  * Model configuration is not compatible with the changes that I made to the BERT layer
* Using a pooler classifier layer
  * Fitting function was not expecting output from a pooler layer; required classifier(?)
  * Pooler layer seems to be distinguishable from the intended classifier layer
* Making a new model to re-order the layers in the right manner
  * Tensor shapes seem to be incompatible when going between layers
  * Attempting to flatten the outputs as they go through to make the tensors uni-dimensional
  * Layers still cannot take in the outputs of previous layers; perhaps there is some missing layer configuration that is required?

# Future Notes
* Issue fixed
  * Downloading models using the TFAutoModelFromSequenceClassification.from_pretrained() function puts the models in the BERT sequence classification architecture and provides a classifier layer that can have its activation changed
    * Also provides working dropout layer