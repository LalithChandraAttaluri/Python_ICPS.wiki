# Report for Lab Assignment 2
## Team Members
### Lalith Chandra Attaluri: 11
### Udaya Byreddy: 25
# Algorithms/Programs:
## Task 1:
To Build a sequential model using keras and to apply Linear regression for calculating loss of the model. Also we are asked to change some features and observe the change.
### Approach:
Initially we have used KerasRegression function and applied Linear regression to calculate the loss of our model. Please find the code snippet below.

![](https://github.com/LalithChandraAttaluri/Python_ICPS/blob/master/Lab_2/Documentation/1a_code.PNG)

Please find the output below.

![](https://github.com/LalithChandraAttaluri/Python_ICPS/blob/master/Lab_2/Documentation/1a_epoch_output.PNG)

![](https://github.com/LalithChandraAttaluri/Python_ICPS/blob/master/Lab_2/Documentation/1a_loss_graph.PNG)

Now we have changed few of the hyper parameters and observed that there is change in the loss graph.Please find the code snippet below.

![](https://github.com/LalithChandraAttaluri/Python_ICPS/blob/master/Lab_2/Documentation/1b_code.PNG)

Please find the output below.

![](https://github.com/LalithChandraAttaluri/Python_ICPS/blob/master/Lab_2/Documentation/1b_epoch_output.PNG)

![](https://github.com/LalithChandraAttaluri/Python_ICPS/blob/master/Lab_2/Documentation/1b_loss_graph.PNG)

## Task 2:
We are asked to implement Logistic Regression on heart disease dataset to calculate loss and plot it on tensor board. Also we are asked to change 3 hyper parameters and observe the changes.
### Approach:
Initially we have used KerasRegression function and applied Logistic regression to calculate the loss of our model and we have plotted the loss on tensor board.Please find the code snippet below.

![](https://github.com/LalithChandraAttaluri/Python_ICPS/blob/master/Lab_2/Documentation/2a_code.PNG)

Please find the output below.

![](https://github.com/LalithChandraAttaluri/Python_ICPS/blob/master/Lab_2/Documentation/2a_epoch_output.PNG)

![](https://github.com/LalithChandraAttaluri/Python_ICPS/blob/master/Lab_2/Documentation/2a_graph_output.PNG)

We have changed three hyper parameters and please find the code snippet below.

![](https://github.com/LalithChandraAttaluri/Python_ICPS/blob/master/Lab_2/Documentation/2b_code.PNG)

Please find the output below.

![](https://github.com/LalithChandraAttaluri/Python_ICPS/blob/master/Lab_2/Documentation/2b_epoch_output.PNG)

![](https://github.com/LalithChandraAttaluri/Python_ICPS/blob/master/Lab_2/Documentation/2b_graph_output.PNG)

## Task 3:
We are asked to implement the classification of images with the help of CNN model on Monkey images data set in Kaggle.
### Approach:
Initially we have imported the dataset and we have resized the data. Then we have created the hidden layers in our moden and then compiled it. Finally we have made model fit to calculate the loss and accuracy. Please find the code snippet below.

![](https://github.com/LalithChandraAttaluri/Python_ICPS/blob/master/Lab_2/Documentation/3_code.PNG)

Please find the output below.

![](https://github.com/LalithChandraAttaluri/Python_ICPS/blob/master/Lab_2/Documentation/3_output.PNG)

## Task 4:
We are asked to implement text classification using CNN model on movie reviews dataset.

### Approach:
Initially we have done word embedding for phrases. Then we have built CNN model and done model fitting. Finally we have plotted the loss of our data. Please find the code snippet below.

![](https://github.com/LalithChandraAttaluri/Python_ICPS/blob/master/Lab_2/Documentation/4_code.PNG)

Please find the output below.

![](https://github.com/LalithChandraAttaluri/Python_ICPS/blob/master/Lab_2/Documentation/4_epoch_output.PNG)

![](https://github.com/LalithChandraAttaluri/Python_ICPS/blob/master/Lab_2/Documentation/4_graph_output.PNG)

## Task 5:
We are asked to implement text classification using LTSM model on movie reviews dataset.
### Algorithm:
Initially we have done word embedding for phrases. Then we have built LTSM model and done model fitting. Finally we have plotted the loss of our data. Please find the code snippet below.

![](https://github.com/LalithChandraAttaluri/Python_ICPS/blob/master/Lab_2/Documentation/5_code.PNG)

Please find the output below.

![](https://github.com/LalithChandraAttaluri/Python_ICPS/blob/master/Lab_2/Documentation/5_epoch_output.PNG)

![](https://github.com/LalithChandraAttaluri/Python_ICPS/blob/master/Lab_2/Documentation/5_graph_output.PNG)

## Task 6:
We are asked to compare the results of CNN model and LTSM model.
### Results of CNN model:

![](https://github.com/LalithChandraAttaluri/Python_ICPS/blob/master/Lab_2/Documentation/4_epoch_output.PNG)

![](https://github.com/LalithChandraAttaluri/Python_ICPS/blob/master/Lab_2/Documentation/4_graph_output.PNG)

### Results of LTSM model:

![](https://github.com/LalithChandraAttaluri/Python_ICPS/blob/master/Lab_2/Documentation/5_epoch_output.PNG)

![](https://github.com/LalithChandraAttaluri/Python_ICPS/blob/master/Lab_2/Documentation/5_graph_output.PNG)

We can observed that LTSM model performs better than CNN model. The accuracy of LTSM model(64.3%) is high compared to CNN model(55.9%) and also loss for CNN is high compared to CNN model.

## Task 7:
We are asked to apply autoencoders on MNIST dataset and to display the encoded and decoded images of respective dataset.
### Algorithm:
Initially we have defined the dimensions for input, encoder and decoder and then used the model to map input for reconstruction. We have created the decoder layer and compiled the model on our training data. We have introduced the noise into our model and reconstructed the images and finally displayed loss and accuracy. Please find the code snippet below.

![](https://github.com/LalithChandraAttaluri/Python_ICPS/blob/master/Lab_2/Documentation/6_code.PNG) 

Please find the output below.

![](https://github.com/LalithChandraAttaluri/Python_ICPS/blob/master/Lab_2/Documentation/6_output.PNG)

## Video Link: https://youtu.be/gLjJ-NoGT4Q