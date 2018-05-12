# INTRODUCTION:
Text Classification is classifying the data based on some feature like email-spam filtering i.e, spam vs ham, sentiment analysis i.e; positives vs negatives.

# OBJECTIVE:
The object of the assignment is to give basic understanding behind the difference in using different text classification on a new dataset which is not used in the class

# Approaches and Methods:
* We first load the data-set that can be found in the data folder into the program for performing classification.
* Then setup the training parameters to train the model
* Import the classes and functions that are needed to train the model.
* We then define the embedding layer to train the model.
* Here we consider using adam optimizer to construct CNN model.
* As the data might not be in a processable way, we need to process the data very much like removing the spaces, unwanted symbols etc before we train the model.
* We then run the models and analyze the results.

# Workflow:
* We initially train and run the models to obtain accuracy and loss over various classifications on the same dataset.
* Load the data in train and test variables
* Set the parameters
* Compute accuracy and loss parameters.
* Repeat the process for all the three text classifications over CNN , RNN and LSTM.
* Every time you run the text classification over a neural network for the considered dataset, make note of the accuracy and loss values that are obtained when running the model

# CONFIGURATION:
Code is built on PYCHARM Software using the advanced version of python programming language v3.6.4.

# Parameters:
max_features
maxlen
batch_size
embedding_dims
filters
kernel_size
hidden_dims
epochs

# EVALUATION & DISCUSSION
Code snippets are provided below:

# Conclusion:
Over this dataset we observe that the highest accuracy is obtained when we perform text classification over the imdb data set while considering the case of lstm. LSTM performs better than both rnn and cnn.
