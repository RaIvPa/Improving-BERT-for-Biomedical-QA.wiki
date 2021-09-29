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

# Reflection
Going into Gadi headfirst was quite intimidating and nerve-wracking. I was attempting to learn how to use the largest supercomputer in the southern hemisphere, so I felt like I needed to walk on eggshells during my learning. Logging into Gadi was a bit confusing at first, as I assumed that I'd need to log in from a browser. However, after finding the documentation for Gadi not too soon after, I learned how to log in and search through the storage infrastructure. I also found out that I needed to use copyq queues for my project, as it was the only one that had external network access. However, it did not have GPU capabilities, so I was a bit confused as to how my experiments were going to run time-efficiently. Thankfully, Diego suggested a plan of using both copyq nodes and gpu nodes to accomplish just that while still being able to access the internet.

During my learning, I realised that I needed to install a few dependencies, thus I attempted to install pip for python. However, I did not know how to do this in a remote context, as I've only ever installed it on my own computer. After searching through the web for possible instructions, I found a sudo install command that I could use in the Linux terminal. I foolishly went ahead and tried to execute the sudo command, despite there being a warning that mentioned that I should try to learn how to install things in Gadi without sudo. I saw that I was going to be "reported", which was terrifying, but the situation was defused after some communications with the staff. From this, I've learned to handle myself in remote infrastructure much more carefully and that I needed to be critical of certain commands that I find online. Thankfully, Diego had provided me with his python libraries, which will make my own dependency installation process a lot easier.

Implementing cosine similarity in the code was a bit difficult at first, as the TensorFlow documentation only showed cos-sim modules for loss and metric measurement and I did not want to use any other libraries outside TensorFlow for this component. I was able to find that using a normalised Dot layer allowed me to use cosine similarity for tensors in the way that I wanted. I've learned that library documentation can be somewhat difficult to search when it comes to a specific effect that the library does not necessarily specialise in. However, I've also learned that determining how other people have accomplished similar goals using the same library is more effective and less time-consuming than learning how they accomplished said goals using other libraries.