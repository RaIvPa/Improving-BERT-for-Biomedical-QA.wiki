# Meeting Agenda
* Discussing json submission of test batch 1
* Reporting on logistic/linear interchangeable head
* Reporting on Gadi usage
  * Still need to run the actual py script using Gadi
* Discussing changing BioMedBERT to PubMedBERT for project

# Meeting Notes
* Ensure that you record parameters, date, version number with each batch of results
* Changes of scores in BioASQ Oracle are strange
  * Need to make a forum post to ask about it
  * Draft needs to be sent to Diego first
* Using a Transformer developed in PyTorch can be done using Keras
  * e.g. TFAutoModel.from_pretrained('biobert_v1.1_pubmed', from_pt=True)
* PubMedBERT can be used instead of BioMedBERT due to BioMedBERT's lack of availability on Huggingface

# Action Items
* Run BERT base model on Gadi
* Write draft forum post and send to Diego
  * Send forum post to BioASQ forum
* Begin experiments on BioBERT and PubMedBERT
   