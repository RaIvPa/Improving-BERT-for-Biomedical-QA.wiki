# Notes
| Model                           | Test Data ROUGE-2 F1 | Training Accuracy | Validation Accuracy |
|---------------------------------|----------------------|-------------------|---------------------|
| Linear BERT w/ logits           | 0.36596              | 0.496             | 0.411               |
| Linear BERT w/ cosine           | 0.36343              | 0.503             | 0.589               |
| Logistic BERT w/ logits         | 0.38592              | 0.685             | 0.589               |
| Logistic BERT w/ cosine         | 0.36384              | 0.685             | 0.589               |
|                                 |                      |                   |                     |
| Linear BioBERT w/ logits        | 0.39402              | 0.5               | 0.411               |
| Linear BioBERT w/ cosine        | 0.35873              | 0.503             | 0.589               |
| Logistic BioBERT w/ logits      | 0.36455              | 0.684             | 0.589               |
| Logistic BioBERT w/ cosine      | 0.35732              | 0.683             | 0.589               |
|                                 |                      |                   |                     |
| Linear ClinicalBERT w/ logits   | 0.37989              | 0.497             | 0.589               |
| Linear ClinicalBERT w/ cosine   | 0.36208              | 0.501             | 0.589               |
| Logistic ClinicalBERT w/ logits | 0.39511              | 0.682             | 0.589               |
| Logistic ClinicalBERT w/ cosine | 0.36926              | 0.683             | 0.589               |
|                                 |                      |                   |                     |
| Linear ConvBERT w/ logits       | 0.39745              | 0.503             | 0.531               |
| Linear ConvBERT w/ cosine       | 0.3872               | 0.504             | 0.466               |
| Logistic ConvBERT w/ logits     | 0.39907              | 0.685             | 0.589               |
| Logistic ConvBERT w/ cosine     | 0.38586              | 0.685             | 0.589               |