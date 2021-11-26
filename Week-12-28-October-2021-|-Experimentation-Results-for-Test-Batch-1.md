# Notes
|Model	|Test Data ROUGE-2 F1	|Training Accuracy	|Validation Accuracy|
|------|------|------|------|
|Linear BERT w/ logits	|0.32935	|0.502	|0.411
|Linear BERT w/ cosine	|0.34367	|0.497	|0.411
|Logistic BERT w/ logits	|0.36465	|0.685	|0.589
|Logistic BERT w/ cosine	|0.34104	|0.685	|0.589
|------|------|------|------|
|Linear BioBERT w/ logits	|0.32339	|0.504	|0.411
|Linear BioBERT w/ cosine	|0.34499	|0.503	|0.589
|Logistic BioBERT w/ logits	|0.30776	|0.684	|0.589
|Logistic BioBERT w/ cosine	|0.34499	|0.684	|0.589
|------|------|------|------|
|Linear ClinicalBERT w/ logits	|0.33724	|0.507	|0.524
|Linear ClinicalBERT w/ cosine	|0.33853	|0.505	|0.411
|Logistic ClinicalBERT w/ logits	|0.34547	|0.684	|0.589
|Logistic ClinicalBERT w/ cosine	|0.34406	|0.682	|0.589
|------|------|------|------|
|Linear ConvBERT w/ logits	|0.34436	|0.498	|0.523
|Linear ConvBERT w/ cosine	|0.34078	|0.501	|0.393
|Logistic ConvBERT w/ logits	|0.34529	|0.704	|0.585
|Logistic ConvBERT w/ cosine	|0.33293	|0.684	|0.599