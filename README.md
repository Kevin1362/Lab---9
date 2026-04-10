# Embedding, Clustering & Vectorization Workshop

## Project Overview
This project demonstrates key Natural Language Processing (NLP) and machine learning concepts, including:

- text vectorization with Bag-of-Words and TF-IDF
- word embeddings with Word2Vec
- semantic similarity using cosine similarity
- Brown-style clustering using co-occurrence statistics
- dimensionality reduction with SVD / LSA
- simple travel-assistant chatbot matching user questions to the closest response

The notebook is designed as a workshop-style lab and includes both explanation and runnable Python code.

## Team Members

- Kevinkumar Patel
- Prajesh Bhatt

## Dataset Description

This notebook uses a mix of **real external text sources** and **small in-notebook example datasets**.

### 1) Wikipedia article text
A section of the notebook uses text from the **Artificial intelligence** article on English Wikipedia (when internet access is available).  
This text is used to demonstrate preprocessing, tokenization, and Word2Vec training on more realistic text.

**How it is used in the notebook**
- fetch article text
- split into sentences
- tokenize into words
- train a Word2Vec model
- inspect semantic similarity between words

### 2) Brown Corpus
The clustering section uses a small subset of the **Brown Corpus** through NLTK.  
This corpus is used to build a co-occurrence matrix and perform Brown-style / hierarchical clustering on words.

**How it is used in the notebook**
- load sample sentences from the Brown Corpus
- build a vocabulary
- create a co-occurrence matrix
- cluster words with hierarchical clustering
- visualize clusters with a dendrogram

### 3) GloVe Pretrained Embeddings
This workshop also references **GloVe (Global Vectors for Word Representation)** pretrained embeddings from Stanford.  
GloVe embeddings are pretrained word vectors that capture semantic relationships between words and are commonly used in NLP tasks.

**How it can be used in the notebook / workshop context**
- load pretrained word vectors
- compare pretrained embeddings with Word2Vec results
- explore semantic similarity between words
- use embeddings for downstream NLP tasks

**Download link**
- Download GloVe pretrained embeddings from: http://nlp.stanford.edu/data/glove.6B.zip

### 4) In-notebook sample text and response datasets
The notebook also contains small manually created sample datasets for demonstration, including:
- a short custom corpus for Word2Vec examples
- travel assistant bus schedule responses
- a small toy text corpus for LSA and clustering

These are included directly inside the notebook for learning and testing purposes.

## Dataset Links and License

### Wikipedia article used in the notebook
- Dataset / source link: https://en.wikipedia.org/wiki/Artificial_intelligence
- Licensing information: English Wikipedia text is generally available under **CC BY-SA 4.0**, with additional terms and some content also available under **GFDL**. Please review the article/source license page before reuse.
- License reference: https://en.wikipedia.org/wiki/Wikipedia:Copyrights
- CC BY-SA 4.0 license text: https://creativecommons.org/licenses/by-sa/4.0/

### Brown Corpus used through NLTK
- NLTK corpus package page: https://www.nltk.org/howto/corpus.html
- NLTK data installer page: https://www.nltk.org/data.html
- Brown Corpus package metadata: https://github.com/nltk/nltk_data/blob/gh-pages/packages/corpora/brown.xml
- Brown Corpus download package: https://raw.githubusercontent.com/nltk/nltk_data/gh-pages/packages/corpora/brown.zip
- License listed by NLTK metadata: **May be used for non-commercial purposes.**

### GloVe pretrained embeddings
- Dataset link: http://nlp.stanford.edu/data/glove.6B.zip
- Project page: https://nlp.stanford.edu/projects/glove/
- Description: Pretrained word embeddings trained on Wikipedia 2014 + Gigaword 5.
- Please review the Stanford GloVe project page for dataset details and usage information before redistribution or reuse.

## Files
- `EmbeddingClusteringVectorizationWorkshop_Solved.ipynb` → solved notebook
- `EmbeddingClusteringVectorizationWorkshop_Solved_UserInput.ipynb` → updated notebook with user input in the travel assistant section
- `requirements.txt` → required Python packages
- `README.md` → project overview, dataset description, and source/license information

## How to Run

### 1. Create and activate a virtual environment
```bash
py -3.11 -m venv .venv
.venv\Scripts\activate
```

### 2. Install dependencies
```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

### 3. Start Jupyter
```bash
jupyter notebook
```

Or open the notebook directly in **VS Code** and select the correct Python kernel.

## Notes
- Some sections try to use online sources or an API key if available.
- The solved notebook includes offline-friendly fallback logic so it can still run for class demonstration.
- For NLTK corpora, you may need to download additional resources the first time you run the notebook.

## License / Academic Use Note
This repository is for educational use as part of a workshop activity.  
Please make sure you follow the license terms of any external dataset or text source before redistributing or reusing it outside the classroom.
