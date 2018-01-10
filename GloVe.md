## Global Vectors for Word Representation (GloVe)

### Comparison with previous models
- **count-based and matrix factorization models (e.g. LSA, HAL):** effectively leverage global statistical information, sub-optimal vector space structure.
- **shallow window-based models (e.g. the skip-gram and the CBOW models):** capture complex linguistic patterns beyond word similarity, but fail to make use of the global co-occurrence statistics.
- **GloVe:** trains on global word-word co-occurrence counts and thus makes efficient use of statistics, shows state-of-the-art performance.

### Methods
- **Co-occurrence Matrix:** 
  - X: word-word co-occurrence matrix
  - Xij: number of times word j occur in the context of word i
  - Xi: the number of times any word k appears in the context of word i
  - Pij = P(wj|wi) = Xij/Xi : the probability of j appearing in the context of word i
  
- **Least Squares Objective**
  - the probability of word j appears in the context of word i:   
  <img src="https://github.com/SauceCat/NLP-Playground/blob/master/word_embedding/images/glove01.png" width=35%>   
  
  - the implied global cross-entropy loss can be calculated as:   
  <img src="https://github.com/SauceCat/NLP-Playground/blob/master/word_embedding/images/glove02.png" width=35%>    
  
  - group together the same values for i and j:   
  <img src="https://github.com/SauceCat/NLP-Playground/blob/master/word_embedding/images/glove03.png" width=30%>   
  
  - cross-entropy loss requires the expensive summation over the entire vocabulary. Instead, we use a least square objective in which the normalization factors in P and Q are discarded:   
  <img src="https://github.com/SauceCat/NLP-Playground/blob/master/word_embedding/images/glove04.png" width=30%>     
  
  - -Xij often takes on very large values and makes the optimization difficult:   
  <img src="https://github.com/SauceCat/NLP-Playground/blob/master/word_embedding/images/glove05.png" width=35%>   
  
  - we can also adjust the weighting factor Xij:  
  <img src="https://github.com/SauceCat/NLP-Playground/blob/master/word_embedding/images/glove06.png" width=35%>      

- **Conclusion**    
GloVe model efficiently leverages global statistical information by by training only on the nonzero elements in a wordword
co-occurrence matrix, and produces a vector space with meaningful sub-structure.
<br><br>