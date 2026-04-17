# Internship-NLP-Assignment-
For practical purposes, the process typically begins with tokenization , which breaks the text into smaller units like words or sentences. Further steps include stop word removal to eliminate common filler words (like "the" or "is") and normalization techniques such as stemming or lemmatization, which reduce words to their base or root forms.

# Internship-NLP-Assignment_2
Featuring Engineering techniques involves :- 1. Bag of Words (BOW): It measures the frequency of the words. The Bag of Words model represents text by counting the frequency of each word in a document, completely ignoring grammar and word order.

2. Term Frequency- Inverse Document Frequency (TF-IDF) :- TF-IDF is a statistical refinement of BoW that evaluates the importance of a word relative to the entire document collection. It consists of two components:
Term Frequency (TF): Measures how often a word appears in a specific document.

Inverse Document Frequency (IDF): Measures how rare a word is across the whole corpus. It penalises common words (like "the") and rewards rare, meaningful words (like "photosynthesis"). 

3. Word2Vec:- It is a foundational NLP technique for feature engineering that converts words into dense, numerical vector representations (word embeddings), which capture the semantic and syntactic relationships between words based on their context in large text corpora.

# Internship-NLP-Assignment_3

A classic Natural Language Processing (NLP) pipeline assignment covering vectorization, similarity measurement, supervised learning (Logistic Regression), and unsupervised learning (K-Means Clustering). 

Step 1: Define Sentences and Create Sentence Vectors

First, we'll define 5 sentences and then use the sentence-transformers library to convert them into numerical vectors (embeddings). This library provides pre-trained models that can capture the semantic meaning of sentences.

Step 2: Apply Cosine Similarity

Cosine similarity measures the cosine of the angle between two non-zero vectors. It is often used to measure document similarity in text analysis. A value of 1 means the vectors are identical, 0 means they are orthogonal (unrelated), and -1 means they are diametrically opposed.

Step 3: Apply a Supervised Model (Demonstration)

For a supervised model, we typically need a dataset with features (our sentence vectors) and corresponding labels. Since we only have 5 sentences and no specific task, I'll demonstrate a hypothetical classification scenario. We'll assign arbitrary labels to these sentences and train a simple Logistic Regression classifier.

Note: In a real-world application, you would need a much larger dataset with meaningful labels for training and testing a supervised model effectively.

Step 4: Apply an Unsupervised Model (K-Means Clustering)

Unsupervised models, like clustering algorithms, try to find patterns or
groupings within data without explicit labels. K-Means is a popular clustering algorithm that partitions data into K clusters. Here, we'll use K-Means to group our 5 sentences based on their vector representations.
We'll choose n_clusters=2 to see if it separates the sentences into two meaningful groups (e.g., animal-related vs. vehicle-related).

# Internship-NLP-Assignment_4_Rule_Based_Chatbot
A rule-based chatbot is a conversational agent that operates based on a predefined set of rules and patterns. It doesn't use artificial intelligence or machine learning in the way more advanced chatbots do. Instead, it relies on a script or a flow chart to understand user input and generate responses. It is a conversational agent that operates on a fixed set of predefined instructions, often following a "if-this-then-that" logic.



