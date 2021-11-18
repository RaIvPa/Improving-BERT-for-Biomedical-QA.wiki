# Meeting Agenda
* Reporting on current cosine similarity implementation and issues that arose during the process
* Reporting on the bugs in implementing the different activations in BioBERT
* Reporting on BioASQ forum post

# Meeting Notes
* Using current cosine similarity code needs to be more modularised for it to be readable and reusable
  * Some of the issues that arose may have been because reading the code was confusing
* BioBERT's issues might be due to a missing architectural component that the BERT base model had
  * Perhaps a certain layer or a part of the classifier?
* BioASQ forum post says that the correct scores are the yellow ones, meaning that my systems outperform the current top ones


# Action Items
* Download extra libraries and models into scratch folder in Gadi
    * Prioritise downloading all models before experimentation
* Include epoch/loss plots in implementation
* Debug BioBERT activations further
* Begin experimentation process on BioBERT and PubMedBERT as soon as possible

# Reflection
Discussing the issues to do with the cosine similarity implementation made me realise that my current way of developing code is quite sloppy. Reading the code made me confused if I had not looked at it recently, let alone someone else viewing it for the first time. I think that I had focused way too much on producing the right results and not enough on refining the process of development. Applying modularisation to the code would make it more readable and reusable, but in the meantime, I might stick with the code I have until the end of the project, for time's sake. I notice that this is an issue that I face in most projects I make, that the code is too confusing to sort through easily and that there is a lack of modularisation. As such, I will endeavour to develop a habit to modularise my code as I go through the development of any project I undertake in the future.