# Notes
* Downloading BioBERT using the TFAutoModel module
* Model doesn't have classifier like the BERT base model
  * Only has the model attention layers
* Attempting to create a classifier
  * Dense layer with the same configuration as the BERT base model
* Test run fails
  * Fitting function needs a dropout layer to proceed
* Attempting to create a dropout layer
  * tf.keras.layers.Dropout
  * Setting the dropout probability to the model configuration's drop-prob
* Test run fails
  * Shape of tensor incompatible with next layer?
* Assessing the layers of the model
  * Model summary shows that the layers are not in the same order as in the other model
  * Perhaps that means they're not connected properly as well?
* Attempting to reconfigure the order of the layers, but every model summary run shows that the layers do not change order
* Need to see if using the BERT base model and simply replacing the BERT attention layers with the BioBERT attention layers is possible
  * Test run
    * Provides the same error of tensor shape mentioned above
    * Perhaps replacing the attention layers disconnected them from the other layers, such as the classifier and dropout layers