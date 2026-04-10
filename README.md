# RNN Sentiment Analysis for IMDB Reviews

## Project Overview

This project focuses on building a sentiment analysis system using Recurrent Neural Networks (RNN). The goal is to classify movie reviews from the IMDB dataset as either positive or negative.

Sentiment analysis is widely used in real-world applications like product reviews, social media analysis, and customer feedback systems. In this project, I explored how deep learning models can understand text data and predict sentiment.



## Objective

The main objective of this project is to:

* Understand how RNNs work for sequential data
* Build a model that can classify text based on sentiment
* Learn basic Natural Language Processing (NLP) techniques



## Dataset

* Dataset: IMDB movie reviews
* Contains labeled reviews (positive / negative)
* Text data is preprocessed before training

Preprocessing steps:

* Tokenization
* Padding sequences
* Converting text into numerical format



## Technologies Used

* Python
* PyTorch / TensorFlow
* NumPy
* Matplotlib



##  Model Architecture

The model is built using a Recurrent Neural Network (RNN), which is suitable for sequential data like text.

Key components:

* Embedding layer (to convert words into vectors)
* RNN layer (to capture sequence information)
* Fully connected layer (for classification)



## Training Process

Steps followed:

1. Text preprocessing and cleaning
2. Converting words into sequences
3. Training the RNN model
4. Evaluating model on test data

Loss function and optimizer were used to improve model performance over multiple epochs.



## Results

* Model successfully classifies reviews as positive or negative
* Accuracy improves with training
* Some misclassifications occur due to complex language patterns



## Key Learnings

* Understanding how RNN handles sequential data
* Basics of NLP preprocessing
* Challenges of working with text data
* Importance of hyperparameter tuning



## Future Improvements

* Use LSTM/GRU instead of basic RNN
* Apply pre-trained embeddings (like GloVe)
* Improve accuracy with better preprocessing
* Deploy model using a web app



## Project Structure

* `RNN_project.ipynb` → Main notebook
* Dataset → IMDB reviews (external)
* Supporting files → preprocessing and training

## About Me

I am a beginner AI/ML developer learning deep learning and NLP by working on real-world datasets. This project helped me understand how models can process and analyze text data.



## Conclusion

This project demonstrates how RNNs can be used for sentiment analysis and gave me hands-on experience with text-based deep learning models.
