# Agenda

* Report on BERT baseline implementation for sentence classification
* Report on BioASQ data preprocessing
* Ask about the sparse categorical cross-entropy working over binary

# Meeting Notes

* Process for creating training data
  * Data is preprocessed into csv columns: question, snippets and ROUGE score; ROUGE scores between question and each snippet is calculated beforehand using a ROUGE module
  * Each question-snippet pair is given a label 1 (part of the end answer) or 0 (not part of the end answer), depending on the top-n sentences based on the ROUGE scores for each sentence (top-5)
  * Feed labels of each pair as training data
* Focus on baseline implementation before implementing variants
* BERT base model might have one output node for each class label

# Action Items

* Link pages to Wiki Homepage
* Use sentence classification model
  * Use _bert-base-uncased_ model
* Implement ROUGE module
  * https://pypi.org/project/rouge/
* Modify data preprocessing code to create question-snippet pairs for each SNIPPET, as well as adding a ROUGE score calculation column and label column for each pair


