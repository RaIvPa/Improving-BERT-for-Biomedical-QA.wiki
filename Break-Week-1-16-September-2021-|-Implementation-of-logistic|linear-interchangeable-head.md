# Notes

* After hours of researching online, found what seems to be relevant documentation to the actual models downloaded
  * https://huggingface.co/transformers/_modules/transformers/modeling_tf_bert.html
  * Initially thought it was this: https://huggingface.co/transformers/model_doc/auto.html
* Architecture of the model has a classifier Dense layer that has no activations
  * Layer activation can be changed by setting it to one of the tf.keras.activations modules
  * model.classifier.activation = (insert activation here)
* Implementing sigmoid activation into classifier
  * Successfully executes
  * Results
    * 'rouge-2': {'f': 0.20897074506242644, 'p': 0.16726075880282354, 'r': 0.3588607177305633}
    * loss=0.624, accuracy=0.689, val_loss=0.651, val_accuracy=0.662
* Implementing linear activation into classifier
  * Results
    * 'rouge-2': {'f': 0.21250581779686245, 'p': 0.17071891392531494, 'r': 0.3647887152263259}}
    * loss=0.207, accuracy=0.5, val_loss=0.214, val_accuracy=0.657
* Sigmoid activation seems to have a higher validation accuracy, while linear has a better F1 score (might be caused by randomisation)


