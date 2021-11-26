# Notes
| Model                           | Test Data ROUGE-2 F1 | Training Accuracy | Validation Accuracy |
|---------------------------------|----------------------|-------------------|---------------------|
| Linear BERT w/ logits           | 0.40385              | 0.494             | 0.589               |
| Linear BERT w/ cosine           | 0.36407              | 0.497             | 0.411               |
| Logistic BERT w/ logits         | 0.40239              | 0.685             | 0.589               |
| Logistic BERT w/ cosine         | 0.37201              | 0.685             | 0.589               |
|                                 |                      |                   |                     |
| Linear BioBERT w/ logits        | 0.38238              | 0.5               | 0.589               |
| Linear BioBERT w/ cosine        | 0.38127              | 0.503             | 0.411               |
| Logistic BioBERT w/ logits      | 0.37472              | 0.683             | 0.589               |
| Logistic BioBERT w/ cosine      | 0.38307              | 0.684             | 0.589               |
|                                 |                      |                   |                     |
| Linear ClinicalBERT w/ logits   | 0.35546              | 0.499             | 0.524               |
| Linear ClinicalBERT w/ cosine   | 0.39719              | 0.501             | 0.589               |
| Logistic ClinicalBERT w/ logits | 0.38333              | 0.682             | 0.589               |
| Logistic ClinicalBERT w/ cosine | 0.39467              | 0.683             | 0.589               |
|                                 |                      |                   |                     |
| Linear ConvBERT w/ logits       | 0.38424              | 0.496             | 0.538               |
| Linear ConvBERT w/ cosine       | 0.36887              | 0.499             | 0.57                |
| Logistic ConvBERT w/ logits     | 0.36867              | 0.685             | 0.607               |
| Logistic ConvBERT w/ cosine     | 0.37698              | 0.685             | 0.589               |