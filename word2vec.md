
## Represent words as vectors

### Iteration Based Methods - word2vec
Iteration-based methods capture cooccurrence of words one at a time instead of capturing all cooccurence 
counts directly like in SVD method. Word2vec is actually a software package includes 2 algorithms (CBOW, Skip-gram) 
and 2 training methods (negative sampling and hierarchical softmax).  

#### continuous bag-of-words (CBOW)
Predicts a center word from the surroudning context in terms of word vectors. V is the input word matrix,
U is the output word matrix. For each word we want to learn both the input and output vectors.  
<br><img src="https://github.com/SauceCat/NLP-Playground/blob/master/word_embedding/images/CBOW.png" width=30% /><br> 
- Generate one hot word vectors for the input context with size **2m**:   
**(x(c-m),...,x(c-1),x(c+1),...,x(c+m) with shape (V, 1))**  
- Get the embedded word vectors for the context: (**n** is the embedded dimension)  
**(v(c-m)=Vx(c-m),v(c-m+1)=Vx(c-m+1),...,v(c+m)=Vx(c+m) with shape (n, 1))**  
- Average all context word vectors, get **v(hat)**.  
- Generate a score vector **z=Uv(hat)(with shape(V, 1))**.  
- Turn the scores into probabilities using **softmax** function.  
- Calculate the cross entropy **H(y(hat), y)** between the predicted probability distribution and 
the one hot vector of the true center word.  
<br><img src="https://github.com/SauceCat/NLP-Playground/blob/master/word_embedding/images/CBOW_obj.png" width=60% /><br> 
    
#### Skip-gram (SG)  
Predicts the context words from a center word. V is the input word matrix,
U is the output word matrix. For each word we want to learn both the input and output vectors.  
<br><img src="https://github.com/SauceCat/NLP-Playground/blob/master/word_embedding/images/SG.png" width=30% /><br> 
- Generate one hot word vector for the center word **x, with shape(V, 1)**   
- Get the embedded word vector for the center word: **v(c)=Vx with shape(n, 1)**   
- Generate a score vector **z=Uv(c)(with shape(V, 1))**.  
- Turn the scores into probabilities using **softmax** function.  
- Calculate the cross entropy **H(y(hat), y)** between the predicted probability distribution and 
the one hot vector of the true context words.  
<br><img src="https://github.com/SauceCat/NLP-Playground/blob/master/word_embedding/images/SG_obj.png" width=60% />

#### Training methods
- **Negative Sampling**  
For softmax function, the summation over the whole vocabulary(V) is computationally huge. 
A simple idea is to approximate it by sampling the negative samples.  
We can build a new objective function that tries to maximize the probability of a word 
and context being in the corpus data if it indeed is, and maximize the probability of a word 
and context not being in the corpus data if it indeed is not. We take a simple maximum 
likelihood approach of these two probabilities.  
    <br><img src="https://github.com/SauceCat/NLP-Playground/blob/master/word_embedding/images/NS_01.png" width=60% /><br>  
Maximizing the likelihood is the same as minimizing the negative log likelihood. 
    <br><img src="https://github.com/SauceCat/NLP-Playground/blob/master/word_embedding/images/NS_02.png" width=60% /><br>  
We can generate the negative half of cost by randomly sampling this negative from the word bank.
Regarding the sampling function **P(W)**, what seems to work best is the Unigram Model raised to the power of 3/4.  
    <br><img src="https://github.com/SauceCat/NLP-Playground/blob/master/word_embedding/images/NS_03.png" width=30% /><br> 
    - Negative Sampling objective function for **CBOW**  
        <br><img src="https://github.com/SauceCat/NLP-Playground/blob/master/word_embedding/images/NS_CBOW.png" width=40% /><br>  
    - Negative Sampling objective function for **Skip-gram**  
        <br><img src="https://github.com/SauceCat/NLP-Playground/blob/master/word_embedding/images/NS_SG.png" width=45% />
    
- **Hierarchical Softmax**  
Hierarchical softmax uses a binary tree (like a binary Huffman tree, which assigns frequent
words shorter paths in the tree) to represent all words in the vocabulary.
Each leaf of the tree is a word, and there is a unique path from root to leaf.
In this model, **there is no output representation for words.**
Instead, each node of the graph (except the root and the leaves) is associated to a vector 
that the model is going to learn.  
    <br><img src="https://github.com/SauceCat/NLP-Playground/blob/master/word_embedding/images/HS.png" width=50%/><br>   
Let **L(w)** be the number of nodes in the path from the root to the leaf **w**.
For instance, **L(w2)** in the above figure is 3.
Let’s write **n(w, i)** as the **i-th** node on this path with associated vector **vn(w,i)**.
So **n(w, 1)** is the root, while **n(w, L(w))** is the father of **w**.
Now for each inner node **n**, we arbitrarily choose one of its
children and call it **ch(n)** (e.g. always the left node). Then, we can
compute the probability as  
    <br><img src="https://github.com/SauceCat/NLP-Playground/blob/master/word_embedding/images/HS_PROB.png" width=60%/><br>   
For example, taking w2 in the above figure, we must take two left edges and then a right 
edge to reach w2 from the root, so  
    <br><img src="https://github.com/SauceCat/NLP-Playground/blob/master/word_embedding/images/HS_example.png" width=60%/><br>   
To train the model, our goal is still to minimize the negative log likelihood **-log P(w|wi)**.
But instead of updating output vectors per word, we update the vectors of the nodes in the binary 
tree that are in the path from root to leaf node.