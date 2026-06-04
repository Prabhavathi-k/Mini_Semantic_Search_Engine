# Mini Semantic Search Engine using FAISS

## Open in Google Colab

[Open Notebook in Colab](https://colab.research.google.com/github/Prabhavathi-k/Mini_Semantic_Search_Engine/blob/main/Mini_Semantic_Search_Engine.ipynb)


## Project Overview

This project demonstrates how to build a mini semantic search engine using Sentence Transformers and FAISS. The system converts text into vector embeddings, stores them in a FAISS index, and retrieves the most semantically similar sentences for a given user query.

This is the same fundamental concept used in modern Retrieval-Augmented Generation (RAG) systems.

---

## Objectives

* Generate sentence embeddings using a pre-trained transformer model.
* Store embeddings in a FAISS vector index.
* Perform semantic similarity search.
* Retrieve the top matching results for user queries.
* Build an interactive command-line interface for continuous searching.

---

## Technologies Used

* Python
* Sentence Transformers
* FAISS
* NumPy

---

## Installation

Install the required dependencies:

```bash
pip install sentence-transformers faiss-cpu numpy
```

---

## Knowledge Base

The project uses a small customer support knowledge base containing information about:

* Password Reset
* Billing Issues
* Account Management
* Login Problems
* Subscription Plans
* Refund Requests
* Account Security
* Account Deletion
* Invoice Downloads
* Account Lock Issues

---

## Project Workflow

1. Create a knowledge base of support-related sentences.
2. Generate embeddings using the `all-MiniLM-L6-v2` model.
3. Normalize embeddings using L2 normalization.
4. Create a FAISS index (`IndexFlatL2`).
5. Store embeddings in the index.
6. Convert user queries into embeddings.
7. Search for the most similar vectors.
8. Display the Top 3 matching results.

---

## Embedding Generation

The project uses:

```python
SentenceTransformer('all-MiniLM-L6-v2')
```

This model generates embeddings with:

* Embedding Dimension: 384
* Output Shape: (10, 384)

Example:

```python
embeddings = model.encode(knowledge_base)
```

---

## FAISS Index Creation

The FAISS index is created using:

```python
index = faiss.IndexFlatL2(384)
```

Embeddings are normalized before indexing:

```python
faiss.normalize_L2(embeddings)
```

Vectors are then added to the index:

```python
index.add(embeddings)
```

---

## Semantic Search

User queries are converted into embeddings and searched against the indexed vectors.

Example:

```python
query_embedding = model.encode([query])
faiss.normalize_L2(query_embedding)

distances, indices = index.search(query_embedding, k=3)
```

The system returns:

* Rank
* Similarity Score
* Matched Sentence

---

## Example Queries

### Query 1

```text
I forgot my password
```

Expected Result:

```text
To reset your password, click on the Forgot Password link.
```

### Query 2

```text
How do I get a refund?
```

Expected Result:

```text
Refund requests are processed within 7 business days.
```

### Query 3

```text
My account is locked
```

Expected Result:

```text
Contact support if your account is locked.
```

---

## Interactive Search

The application supports continuous searching through a command-line interface.

Example:

```text
Enter query: refund policy
```

The system displays the Top 3 most relevant results.

To exit:

```text
exit
```

---

## Project Structure

```text
project/
│
├── semantic_search.py
├── README.md
└── theory_answers.md
```

---

## Learning Outcomes

Through this project, the following concepts were explored:

* Text Embeddings
* Semantic Search
* Vector Databases
* FAISS Indexing
* Similarity Search
* Retrieval-Augmented Generation (RAG) Foundations

---

## Conclusion

This project demonstrates how semantic search systems retrieve information based on meaning rather than exact keyword matching. By combining Sentence Transformers with FAISS, we can efficiently build scalable retrieval systems that form the foundation of modern AI-powered search and RAG applications.
