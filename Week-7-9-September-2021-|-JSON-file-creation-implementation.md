# Notes

* Need to take pre-existing test batch json files and replace certain factors
* Per question, need to replace the following exact answers:
  * yesno = "yes"
  * summary = ""
  * factoid = ""
  * list = ""
* Implementing json file generation code
  * Recycling json code from the dataset creation code
* Need to use the .dump() function
  * Creates json contents based on an input dictionary and places them into a target json file
* First run
  * Content is placed correctly, but the file is unreadable
    * Everything is placed right next to each other

# Future Notes
* Diego has given me the advice of using the "indent" parameter to make the json file readable
  * File is not required to be readable for the BioASQ Oracle, but will implement anyway for the sake of future viewers
* Adding indent parameter, setting it to 4
* Second run
  * Content is placed correctly and the file structure looks similar to the original BioASQ json file structure