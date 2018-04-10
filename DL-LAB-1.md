`**Introduction**`:

Logistic Regression is the predictive analysis of the data to explain the relationship between one dependent binary variable and one or more nominal, ordinal independent variables.

`**Objective**`:

Main objective of the lab assignment is to
learn about the logistic regression
workflow graph in tensorboard
hyperparameters

`**Approach**`:

The approach for the assignment can be defined as simple steps given below:
Importing Data from Dataset
Assigning X and Y Placeholders
Variable Weights and Bias Collection
Construction of prediction model
Optimize model for less errors
Train model for the training data
Compare the prediction and actual model variables
Compute the accuracy of the model

`**Parameters**`:

Parameters set in the assignment are listed below:
Learning Rate = 0.0001/0.001/0.01
Number of Training Epochs used 
Size of the batch 
Displaying step

`**Workflow**`:

The workflow of Logistic Regression on a Model performed on MNIST Dataset is shown in Tensor Board.

![](https://github.com/VyshnaviPerla/DL-LAB/blob/master/DOCUMENTATION/graph.jpeg?raw=true)

`**Dataset**`:

The dataset used is MNIST Dataset.
This is probably one of the most popular databases used for training various image processing systems.
Each image is 28 x 28 pixels, flatten to be a 1D tensor of size 784. Each comes with a label.

`**Configuration**`:
Python 3.6.4

`**Evaluation & Discussion**`:

![](https://github.com/VyshnaviPerla/DL-LAB/blob/master/DOCUMENTATION/accuracy.jpeg?raw=true)

![](https://github.com/VyshnaviPerla/DL-LAB/blob/master/DOCUMENTATION/tensor%20flow.jpeg?raw=true)

![](https://github.com/VyshnaviPerla/DL-LAB/blob/master/DOCUMENTATION/parameters%20(1).jpeg?raw=true)

![](https://github.com/VyshnaviPerla/DL-LAB/blob/master/DOCUMENTATION/parameters%20(2).jpeg?raw=true)

![](https://github.com/VyshnaviPerla/DL-LAB/blob/master/DOCUMENTATION/parameters(3).jpeg?raw=true)

`**conclusion**`:

After performing Logistic Regression on MNIST Dataset, by changing hyper parameters the following conclusions are drawn from the results:

With constant batch size and epoch number, as the learning rate increases the accuracy of the model increases.

With constant learning rate and epoch number, as the batch size increases the accuracy of the model decreases.

With constant learning rate and batch size, as the epoch number increases accuracy of the model increases.


