# Meeting Agenda
* Report on Gadi usage learning
* Discuss issues with using Gadi
  * Talk about sudo mistake
  * Ask about the project folders in Gadi database and where they are
* Report on cosine similarity implementation
* Report on BioASQ forum post

# Meeting Notes
* Diego has a directory filled with libraries that I can use to save on space in my own scratch directory
  *  PYTHONPATH=/home/576/dma576/lib/python3.7/site-packages
* Steps for implementing models
  * Download models in copyq queue into Gadi storage
  * Interrupt the execution once the models have been downloaded into Gadi
  * Change model checkpoint to path of model in Gadi storage
  * Train and test model in gpuvolta queue for GPUs
* Diego asked to clarify the premise of my thesis experimentation
  * Linear/sigmoid activation switching followed by cosine similarity ranking
  * May need to do only some if time doesn't allow for all
    * Refer to contingency plan for model experimentation priority
* BioASQ organisers should take around a week to answer forum post


# Action Items
* Run program with cosine similarity implementation and report results to Diego
  * Perform this with both sigmoid and linear activation
* Download extra libraries and models into scratch folder in Gadi
  * Prioritise downloading all models before experimentation
* Set up experimentation sheets for models
  * Include epoch/loss plots
* Begin experimentation process on BioBERT and PubMedBERT
* Follow up on BioASQ forum post