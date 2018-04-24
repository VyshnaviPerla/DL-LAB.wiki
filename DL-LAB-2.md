# Introduction
Text classification is the classification of text documents into certain categories using machine learning to automate the tasks which makes whole process fast and efficient.
# Objective
•	Text classification
•	CNN
•	Generating work flow graph in Tensor Board.
•	Changing parameters
# METHODS:
The dataset used MNIST is very large and so the batch size data points dimensions and variables are changed.
•	Import data from datasets
•	Assign x & y
•	Collect Variable weights
•	Optimize 
•	Construct model
•	Train
•	Compare
•	Compute accuracy
•	Change parameters
# Parameters
Below are the parameters set for the assignment:
ALLOW_SOFT_PLACEMENT=True
BATCH_SIZE=64
CHECKPOINT_EVERY=100
DEV_SAMPLE_PERCENTAGE=0.1
DROPOUT_KEEP_PROB=0.5
EMBEDDING_DIM=128
EVALUATE_EVERY=100
FILTER_SIZES=3,4,5
L2_REG_LAMBDA=0.0
LOG_DEVICE_PLACEMENT=False NUM_CHECKPOINTS=5
NUM_EPOCHS=200
NUM_FILTERS=128
# WORKFLOW
![](https://github.com/VyshnaviPerla/DL-LAB/blob/master/DL%20LAB%202/documentation/WhatsApp%20Image%202018-04-23%20at%209.27.04%20PM.jpeg?raw=true)
# DATASET:
CSV filE
Kaggle Consumer Finance Complaint Dataset
# Configuration
For executing the tasks given in the lab assignment, advanced version of Python 3.6.4 is used and the code is built in PYCHARM Software.

# Evaluation
The code snippets are provided below evaluating the performance of text classification on Kaggle Consumer Finance Complaint Dataset.
cnn.py CNN model class is created which defines the training model for the text classification. The model is set by initializing input X & Y using place holders. 
![](https://github.com/VyshnaviPerla/DL-LAB/blob/master/DL%20LAB%202/documentation/WhatsApp%20Image%202018-04-23%20at%209.27.55%20PM%20(1).jpeg?raw=true)
![](https://github.com/VyshnaviPerla/DL-LAB/blob/master/DL%20LAB%202/documentation/WhatsApp%20Image%202018-04-23%20at%209.27.55%20PM%20(2).jpeg?raw=true)
![](https://github.com/VyshnaviPerla/DL-LAB/blob/master/DL%20LAB%202/documentation/WhatsApp%20Image%202018-04-23%20at%209.27.55%20PM.jpeg?raw=true)
![](https://github.com/VyshnaviPerla/DL-LAB/blob/master/DL%20LAB%202/documentation/WhatsApp%20Image%202018-04-23%20at%209.28.36%20PM%20(1).jpeg?raw=true)
![](https://github.com/VyshnaviPerla/DL-LAB/blob/master/DL%20LAB%202/documentation/WhatsApp%20Image%202018-04-23%20at%209.28.36%20PM%20(2).jpeg?raw=true)
![](https://github.com/VyshnaviPerla/DL-LAB/blob/master/DL%20LAB%202/documentation/WhatsApp%20Image%202018-04-23%20at%209.28.36%20PM%20(3).jpeg?raw=true)
![](https://github.com/VyshnaviPerla/DL-LAB/blob/master/DL%20LAB%202/documentation/WhatsApp%20Image%202018-04-23%20at%209.28.36%20PM%20(5).jpeg?raw=true)
![](https://github.com/VyshnaviPerla/DL-LAB/blob/master/DL%20LAB%202/documentation/WhatsApp%20Image%202018-04-23%20at%209.28.36%20PM.jpeg?raw=true)
![](https://github.com/VyshnaviPerla/DL-LAB/blob/master/DL%20LAB%202/documentation/WhatsApp%20Image%202018-04-23%20at%209.28.37%20PM.jpeg?raw=true)

# RESULTS:

•	Accuracy=0.01 – 1000 steps

 ![](https://github.com/VyshnaviPerla/DL-LAB/blob/master/DL%20LAB%202/documentation/5.PNG?raw=true)
•	Every 100th step

![](https://github.com/VyshnaviPerla/DL-LAB/blob/master/DL%20LAB%202/documentation/6.PNG?raw=true)
 
•	Loss=0.01 – 1000 steps

![](https://github.com/VyshnaviPerla/DL-LAB/blob/master/DL%20LAB%202/documentation/7.PNG?raw=true)
 
•	Every 100th  step
 
![](https://github.com/VyshnaviPerla/DL-LAB/blob/master/DL%20LAB%202/documentation/8.PNG?raw=true)

•	Accuracy=0.1 – 1000 steps

![](https://github.com/VyshnaviPerla/DL-LAB/blob/master/DL%20LAB%202/documentation/1.PNG?raw=true)
 
•	Every 100th step

![](https://github.com/VyshnaviPerla/DL-LAB/blob/master/DL%20LAB%202/documentation/2.PNG?raw=true)
 
•	Loss=0.1 – 1000 steps

![](https://github.com/VyshnaviPerla/DL-LAB/blob/master/DL%20LAB%202/documentation/3.PNG?raw=true)
 
•	Every 100th step

![](https://github.com/VyshnaviPerla/DL-LAB/blob/master/DL%20LAB%202/documentation/4.PNG?raw=true) 

# CONCLUSION:
•	Accuracy increases
•	Cross entropy decreases
