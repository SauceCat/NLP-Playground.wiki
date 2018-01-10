
### Intrinsic Evaluation Example: Word Vector Analogies: a : b : : c : ?
<img src="https://github.com/SauceCat/NLP-Playground/blob/master/word_embedding/images/eval01.png" width=35%>    

Ideally, we want **xb - xa = xd - xc** (For instance, queen – king = actress – actor). This implies
that we want xb - xa + xc = xd. Thus we identify the vector xd which maximizes the normalized dot-product between the two word vectors.   
  
**Semantic testing example:**   
<br><img src="https://github.com/SauceCat/NLP-Playground/blob/master/word_embedding/images/eval02.png" width=50%>     

**Syntax testing example:**   
<br><img src="https://github.com/SauceCat/NLP-Playground/blob/master/word_embedding/images/eval03.png" width=35%> 

### Intrinsic Evaluation Example: Correlation Evaluation
Another simple way to evaluate the quality of word vectors is by asking humans to assess the similarity between two words on a fixed scale (say 0-10) and then comparing this with the cosine similarity between the corresponding word vectors. This has been done on various datasets that contain human judgement survey data.   