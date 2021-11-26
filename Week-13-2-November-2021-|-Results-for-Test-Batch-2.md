# Notes
| Model                           | Test Data ROUGE-2 F1 | Training Accuracy | Validation Accuracy |
|---------------------------------|----------------------|-------------------|---------------------|
| Linear BERT w/ logits           | 0.41458              | 0.504             | 0.411               |
| Linear BERT w/ cosine           | 0.39786              | 0.499             | 0.411               |
| Logistic BERT w/ logits         | 0.35534              | 0.685             | 0.589               |
| Logistic BERT w/ cosine         | 0.40215              | 0.685             | 0.589               |
|                                 |                      |                   |                     |
| Linear BioBERT w/ logits        | 0.38358              | 0.505             | 0.589               |
| Linear BioBERT w/ cosine        | 0.38084              | 0.499             | 0.411               |
| Logistic BioBERT w/ logits      | 0.34786              | 0.684             | 0.589               |
| Logistic BioBERT w/ cosine      | 0.38451              | 0.683             | 0.589               |
|                                 |                      |                   |                     |
| Linear ClinicalBERT w/ logits   | 0.398                | 0.498             | 0.589               |
| Linear ClinicalBERT w/ cosine   | 0.38246              | 0.505             | 0.411               |
| Logistic ClinicalBERT w/ logits | 0.42747              | 0.683             | 0.589               |
| Logistic ClinicalBERT w/ cosine | 0.37497              | 0.683             | 0.589               |
|                                 |                      |                   |                     |
| Linear ConvBERT w/ logits       | 0.3796               | 0.501             | 0.533               |
| Linear ConvBERT w/ cosine       | 0.39801              | 0.496             | 0.497               |
| Logistic ConvBERT w/ logits     | 0.41785              | 0.685             | 0.619               |
| Logistic ConvBERT w/ cosine     | 0.39539              | 0.685             | 0.589               |