
## Represent words as vectors
### one-hot vector  
Represent every word as an (V, 1) vector, with all 0s and one 1 at the index of that word
in the sorted english language and V is the size of the vocabulary.  
- represent each word as a completely independent entity
- does not provide any notion of similarity between words
    
  <br><img src="https://github.com/SauceCat/NLP-Playground/blob/master/word_embedding/images/one-hot.png" width=60%/>
  <br><br>
  
### SVD based methods
Generate an co-occurrence matrix, X. Apply SVD on X, get X = USV^T. 
Select the first k columns of U to get a k-dimensional word vectors.  
- two ways to construct **word co-occurrence matrix**
  - **Word-Document Matrix**  
  Loop over billions of documents and for each time word i appears in document j, we add one to entry Xij.  
  Shape of X: (V, M), M scales with the number of documents.  
  - **Window based Co-occurrence Matrix**   
  Count the number of times each word appears inside a window of a particular size
  around the word of interest. The matrix X becomes affinity matrix.  
  Shape of X: (V, V)  

- Applying **SVD** to the cooccurrence matrix  
  <br><img src="https://github.com/SauceCat/NLP-Playground/blob/master/word_embedding/images/SVD.png" width=60%/> 
  <img src="https://github.com/SauceCat/NLP-Playground/blob/master/word_embedding/images/reduct_SVD.png" width=60%/><br>  
  
- **Conclusions**  
SVD based methods do not scale well for big matrices (always sparse) and it is hard to incorporate new words or documents.
However, count-based method make an efficient use of the statistics.  
<br><br>