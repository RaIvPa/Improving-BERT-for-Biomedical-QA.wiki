# Notes

* Need to separate the process into two parts
  * Combining the predicted logits and their respective snippets together
  * Ranking the snippets based on their respective logits
* .predict() seems to produce logits in the same order as their respective snippets within the dataset
  * Need to simply create a conceptual attachment between a question, its given snippets and their respective logits
* Error occurs during initial testing
  * All the snippets and their logits attach to the first question
* Implementing a question tracker to determine when the question changes
  * Test shows that the implementation works as intended