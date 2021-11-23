# Notes

* Creating a list for the indices of the top 3 snippets within the list containing them
  * Will need to update these indices as I compare the snippets
* Comparing snippets using logits
  * If the top-3 indices list has less than 3 indices stored, just add the current snippet's index
  * After that, each snippet will be compared against every other snippet in the snippet list to determine whether it is to be included in the top 3for question in q_list:
* Appending the snippets together to form the final answer
  * Compare the snippets to each other to determine the highest ranking one
  * Highest ranking is concatenated first, followed by the second, then the third
  * Summary is created
* Issues
  * Comparator used to compare logits was the opposite of what was required
    * Accidentally used < instead of >
  * Snippets from other questions would be appended to a question's final answer
    * Fixed by making sure that the question being answered was tracked properly; question being tracked would stay "tracked" past its final answer