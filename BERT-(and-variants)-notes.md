!["BERT"](https://miro.medium.com/max/300/0*2XpE-VjhhLGkFDYg.jpg "BERT")
# Pre-Training
* BERT pre-trains on Masked Language Model (MLM) and Next Sentence Prediction (NSP) losses
* For specific NLP tasks like QnA, an additional layer is usually placed onto the model and then Fine Tuning technique is applied to update weights in all layers
    * Potentially not the final layer - need to clear up with prof: https://stats.stackexchange.com/questions/255364/fine-tuning-vs-joint-training-vs-feature-extraction
* ALBERT replace NSP with Sentence Order Prediction (SOP) loss; more difficult than NSP, so pre-trained model performs better

# Parameters
* BERT has 110M parameters, BERT-Large has 340M
* ALBERT-reg has 12M parameters, ALBERT-Large 18M
    * Parameter sharing between layers

# Other Notes
* ALBERT paper lists out hyperparameters they used for SQuAD and other tasks; should start from those

# Reference Papers
* BERT: https://arxiv.org/pdf/1810.04805.pdf
* ALBERT: https://arxiv.org/pdf/1909.11942.pdf