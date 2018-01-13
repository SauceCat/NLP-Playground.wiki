## PV-DM

Every paragraph is mapped to a unique vector, represented by a column in matrix **D** and every word is also mapped to a unique vector, represented by a column in matrix **W**. The paragraph vector and word vectors are averaged or concatenated to predict the next word in a context.  

In other words, when predicting the next word given a number of context words, the paragraph vectors are also asked to contribute to the prediction task of the next word given many contexts sampled from the paragraph. **So the major different between this model and CBOW model is, here h is constructed from W and D.**  
<br><center><img src='https://github.com/SauceCat/NLP-Playground/blob/master/doc2vec/images/word2vec.png' width=50%></center><br>

The paragraph token can be thought of as another word. It acts as a memory that remembers what is missing from the current context – or the topic of the paragraph. For this reason, this model is named **Distributed Memory Model of Paragraph Vectors (PV-DM)**.  
<br><center><img src='https://github.com/SauceCat/NLP-Playground/blob/master/doc2vec/images/PV_DM.png' width=50%></center><br><br>

The contexts are fixed-length and sampled from a sliding window over the paragraph. The paragraph vector is shared across all contexts generated from the same paragraph but not across paragraphs. The word vector matrix W, how-ever, is shared across paragraphs.  

At prediction time, one needs to perform an inference step to compute the paragraph vector for a new paragraph. This is also obtained by gradient descent. In this step, the parameters for the rest of the model, the word vectors W and the softmax weights, are fixed.  

>Paragraph vectors also address some of the key weaknesses of bag-of-words models.
>1. They inherit an important property of the word vectors: the semantics of the words.  
>2. They take into consideration the word order, at least in a small context.  

## PV-DBOW
Another way is to ignore the context words in the input, but force the model to predict words randomly sampled from the paragraph in the output given the Paragraph Vector. This technique is named as **Distributed Bag of Words (PV-DBOW)**, which is similar to the skip-gram model of word2vec.  
<br><center><img src='https://github.com/SauceCat/NLP-Playground/blob/master/doc2vec/images/PV_DBOW.png' width=50%></center><br>
  
Compared with the distributed memory model, this model requires to store less data. We only need to store the softmax weights as opposed to both softmax weights and word vectors in the previous model.


## In practice
PV-DM alone usually works well for most tasks (with state-of-art performances), but its combination with PV-DBOW is usually more consistent across many tasks that we try and therefore strongly recommended.