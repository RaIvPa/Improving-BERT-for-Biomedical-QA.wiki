# Notes
| Model                           | Test Data ROUGE-2 F1 | Training Accuracy | Validation Accuracy |
|---------------------------------|----------------------|-------------------|---------------------|
| Linear BERT w/ logits           | 0.36546              | 0.504             | 0.411               |
| Linear BERT w/ cosine           | 0.381                | 0.496             | 0.411               |
| Logistic BERT w/ logits         | 0.39006              | 0.685             | 0.589               |
| Logistic BERT w/ cosine         | 0.38807              | 0.685             | 0.589               |
|                                 |                      |                   |                     |
| Linear BioBERT w/ logits        | 0.39557              | 0.504             | 0.589               |
| Linear BioBERT w/ cosine        | 0.38808              | 0.496             | 0.589               |
| Logistic BioBERT w/ logits      | 0.39259              | 0.684             | 0.589               |
| Logistic BioBERT w/ cosine      | 0.38646              | 0.685             | 0.589               |
|                                 |                      |                   |                     |
| Linear ClinicalBERT w/ logits   | 0.38437              | 0.5               | 0.49                |
| Linear ClinicalBERT w/ cosine   | 0.38394              | 0.506             | 0.589               |
| Logistic ClinicalBERT w/ logits | 0.3908               | 0.684             | 0.589               |
| Logistic ClinicalBERT w/ cosine | 0.38004              | 0.683             | 0.589               |
|                                 |                      |                   |                     |
| Linear ConvBERT w/ logits       | 0.3706               | 0.499             | 0.411               |
| Linear ConvBERT w/ cosine       | 0.37938              | 0.502             | 0.411               |
| Logistic ConvBERT w/ logits     | 0.38921              | 0.685             | 0.589               |
| Logistic ConvBERT w/ cosine     | 0.36187              | 0.685             | 0.589               |