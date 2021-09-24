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
   

# Reflection
This week was quite productive due to the fact that I implemented the 43 folders method, as suggested by Diego. It was quite surprising to see that the my system's scores provided by BioASQ Oracle were the highest for test batch 1 and one of the highest for test batches 2 and 3. However, it was disappointing and confusing to see that the scores were lowered for some unknown reason when I submitted my results into the Oracle database. I'm not too disappointed by the results, as those came from a system which used the BERT base model. Biomedical-specialised BERT variants should produce better results.

As the weeks go by, I realise that I am behind schedule and that I may need to do two biomedical BERT variants a week to catch up to my schedule. However, the buffer weeks compensated for the delays in schedule that I've experienced so far, so I just need to ensure that I stick to the schedule from now on. I also have the contingencies which I had planned in case I did not have enough time to experiment on all the intended BERT variants, such as excluding RoBERTa, DistilBERT and so on from the experimentation process.

I am uncertain as to whether I am actually changing the classification head's activation function. Despite the different results in loss and accuracy, there seems to be negligible difference in the actual ROUGE results. Furthermore, the differences in the way that the linear and sigmoid activations work may cause one activation to be more reliable than the other for ALL the models I am to experiment on. Perhaps I will need to perform more research on the inner workings of the BERT models and their relationship with both activations. 