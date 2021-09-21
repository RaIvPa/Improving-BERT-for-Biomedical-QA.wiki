# Initial implementation runs for different regression training approaches


| Linear Regression - BERT base model (with only training data)  | Logistic Regression - BERT base model (with only training data) |
| ------------- | ------------- |
| Loss: 4.4516  | Loss: 0.6272  |
| Accuracy: 0.5377  | Accuracy: 0.6929  |


# Results from different modifications


| ROUGE-2 F1 score | Modifications |
| --------------- | --------------- |
| 0.15 | Different ROUGE metric library
| 0.17 | With absolute functions in snippet ranking function
| 0.20 | Without absolute functions in snippet ranking function
| 0.21 | Without absolute functions in snippet ranking function, using Mean Squared Error loss function due to learning that BERT base model had a linear head
| 0.21 | Without absolute functions, meansquarederror loss, 8 epochs - metrics per epoch recorded below (5th and 8th epoch not recorded)
  * Epoch 1/8 [12:39<1:28:33, 759.09s/epoch, loss=0.218, accuracy=0.5, val_loss=0.231, val_accuracy=0.338]
  * Epoch 2/8 [24:56<1:14:36, 746.07s/epoch, loss=0.216, accuracy=0.494, val_loss=0.236, val_accuracy=0.662]
  * Epoch 3/8 [37:13<1:01:49, 741.99s/epoch, loss=0.216, accuracy=0.506, val_loss=0.224, val_accuracy=0.662]
  * Epoch 4/8 [49:31<49:21, 740.34s/epoch, loss=0.216, accuracy=0.495, val_loss=0.224, val_accuracy=0.338]
  * Epoch 6/8 [1:14:04<24:36, 738.23s/epoch, loss=0.215, accuracy=0.485, val_loss=0.226, val_accuracy=0.662]
  * Epoch 7/8 [1:26:20<12:17, 737.53s/epoch, loss=0.214, accuracy=0.516, val_loss=0.224, val_accuracy=0.338]

# Results during classifier switching implementation

## Sigmoid activation (BERT base model)
  * 'rouge-2': {'f': 0.20897074506242644, 'p': 0.16726075880282354, 'r': 0.3588607177305633}
  * loss=0.624, accuracy=0.689, val_loss=0.651, val_accuracy=0.662
## Linear activation (BERT base model)
  * 'rouge-2': {'f': 0.21250581779686245, 'p': 0.17071891392531494, 'r': 0.3647887152263259}}
  * loss=0.207, accuracy=0.5, val_loss=0.214, val_accuracy=0.657

# BioASQ 8b test batch results 

## Test batch 1: 20/09/2021
  * ROUGE-2: 0.5985
  * ROUGE-SU4: 0.6077
## Test batch 2: 21/09/2021
  * ROUGE-2: 0.5544 
  * ROUGE-SU4: 0.5626