# Notes
* Pre-processing
  * Typically consists of tokenising the input sequences through the model tokeniser before feeding them into the Transformer model
  * Also includes the processing of input data to be compatible with the chosen model's tokeniser
  * Most Transformer models take inputs using tensors, which are n-dimensional arrays
    * Tensors typically include the input IDs, which represent the different input pieces within the sequence
  * When the input ID list only represents one sequence, a new dimension needs to be added on top of the input ID list, then it is converted into a tensor to be sent through the BERT model.
  * Auto-choosers for tokenisers are available in Huggingface, letting the API choose the appropriate tokeniser based on a given "checkpoint"
* Model processing
  * Consists of bringing the tokenised input IDs into the model to transform into attention-applied vectors
  * Transformer model encodes, decodes or both based on its nature
    * Transformer model produces resulting hidden state vectors to be used for a downstream task (e.g. sentence classification, question answering etc.)
  * Batching is the act of sending multiple sequences through a model all at once. A sequence can even be batched by itself.
     * Sequences that do not have the same length need padding to compensate for the difference. This allows them to be placed into a tensor. The tokenizer's padding token ID is found through tokenizer.pad_token_id.
     * If not addressed, models will contextualise even the padding tokens. The model needs to be instructed to ignore the padding tokens by their ID.
     * Using tokenizer() handles all of the above processes, such as input IDs and placing into tensors, and even handles padding, tensor type returned and truncation (for sequences that exceed max length).
  