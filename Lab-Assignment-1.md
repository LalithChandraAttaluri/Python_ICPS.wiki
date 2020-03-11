# Report for Lab Assignment 1
## Team Members
### Lalith Chandra Attaluri: 11
### Udaya Byreddy: 25
# Objective
The main objective is to get familiarized with some basic concepts of Python such as Strings, Sub strings, Lists, tuples, OOPS, concatenation, functions, Class, sub class, Inheritance, Super class and Multiple Inheritance. Also we will be getting familiarized with some concepts of Machine learning such as Classification, Regression and Clustering and we will be applying few models such as Naive Bayes, SVM and KNN to draw useful insights on the data.

1. Find all possible subsets from collection of integers that might contain duplicates. Do not include null subset.
2. Concatenate two dictionaries and sort the concatenated dictionary by value.
3. Create a python program for Airline Booking Reservation System.
4. Go to https://catalog.umkc.edu/course-offerings/graduate/comp-sci/ and fetch the course name and overview of course 
   using BeautifulSoup package.
5. Perform three classification algorithms Naïve Bayes, SVM and KNN on any dataset.
6. Apply K-means on the dataset and report which K is the best using the elbow method.
7. Write a program in which take an Input file, use the simple approach to summarize a text file, read the data, tokenize 
   the text into words and apply lemmatization technique on each word, find all the trigrams for the words, extract the 
   top 10 of the most repeated trigrams based on their count, find all the sentences with the most repeated trigrams, 
   extract those sentences and concatenate and print the concatenated result.
8. Create Multiple Regression by choosing a dataset of your choice. Evaluate the model using RMSE and R2.

# Algorithms/Programs
# 1. Find all possible subsets from collection of integers that might contain duplicates. Do not include null subset.
### Program Flow:
* Take an empty list.
* One for loop for to define the starting point to slice the sublist.
* Another for loop inside initial for loop to define the end point to slice sublist.
* Before appending the sliced sublist to the list we have to check whether it is already present or not. If already present we have to skip and go to the next one.
* Display the final result.
### Code:

![](https://github.com/LalithChandraAttaluri/Python_ICPS/blob/master/Lab_1/Documentation/Ques1_code.PNG) 

### Output:

![](https://github.com/LalithChandraAttaluri/Python_ICPS/blob/master/Lab_1/Documentation/Ques1_output.PNG)

# 2. Concatenate two dictionaries and sort the concatenated dictionary by value.
### Program flow:
* Define the two dictionaries in which the concatenation has to happen.
* Concatenate the two dictionaries based on the key values.
* Perform the sorting the concatenated dictionary based on the values in the dictionary.
* Display the final result.
### Code:

![](https://github.com/LalithChandraAttaluri/Python_ICPS/blob/master/Lab_1/Documentation/Ques2_code.PNG)

### Output:

![](https://github.com/LalithChandraAttaluri/Python_ICPS/blob/master/Lab_1/Documentation/Ques2_output.PNG)

# 3. Create a python program for Airline Booking Reservation System.
### Program flow:
* Define a default constructor for Flight class where the execution begins. This class displays Flight name and FLight number.
* Define a constructor for employee class in which the employee details are displayed.
* Define a constructor for Passenger class in which the basic details of passenger are collected.
* Define a constructor for Baggage class in which the baggage fare is calculated. In this class if the checked bags are more than two an extra charge of 100 is charged for each extra bag.
*  Define a constructor for Fare class which is sub class of Baggage. Here a different is added to the baggage fare based on mode of booking. If the booking is online 300 is charged or if the booking is at counter 150 will be added to the baggage fare.
* Define a constructor for Ticket class which inherits both passenger and Ticket class. Here if the class is Business then an extra amount of 100 is added to the previous fare or the previous fare is returned.
* Display the final result.
### Code:

![](https://github.com/LalithChandraAttaluri/Python_ICPS/blob/master/Lab_1/Documentation/Ques3_code.PNG) 

### Output:

![](https://github.com/LalithChandraAttaluri/Python_ICPS/blob/master/Lab_1/Documentation/Ques3_output.PNG)

# 4. Go to https://catalog.umkc.edu/course-offerings/graduate/comp-sci/ and fetch the course name and overview of course 
   using BeautifulSoup package.
### Program Flow:
* Fetch the content from the given URL.
* Scrapp the extracted content using BeautifulSoup.
* Display the title class and courseblockdesc class.
### Code:

![](https://github.com/LalithChandraAttaluri/Python_ICPS/blob/master/Lab_1/Documentation/Ques4_code.PNG)

### Output:

![](https://github.com/LalithChandraAttaluri/Python_ICPS/blob/master/Lab_1/Documentation/Ques4_output.PNG)

# 5. Perform three classification algorithms Naïve Bayes, SVM and KNN on any dataset.
### Program Flow:
* Import the data from the selected dataset.
* Display the total number of null values in the imported data.
* Drop the null values from the data.
* Find the top 5 most correlated variables to the target.
* Split the data into training and test data.
* Fit the data into three models Navie Bayes, SVM and KNN and calculate Mean Square error.
* Display the model name whoose MSE is low is best.
### Code:

![](https://github.com/LalithChandraAttaluri/Python_ICPS/blob/master/Lab_1/Documentation/Ques5_code.PNG)

### Output:

![](https://github.com/LalithChandraAttaluri/Python_ICPS/blob/master/Lab_1/Documentation/Ques5_output.PNG)

# 6. Apply K-means on the dataset and report which K is the best using the elbow method.
### Program flow:
* Import the data from the selected dataset.
* Display the total number of null values in the imported data.
* Drop the null values from the data.
* Find the top 5 most correlated variables to the target.
* Perform pre processing on the data.
* Assign data to the independent variable and target variable.
* Fit the K-Means model and evaluate the model based on Silhouette score.
* Plot the elbow curve to determine ideal K value.
### Code:

![](https://github.com/LalithChandraAttaluri/Python_ICPS/blob/master/Lab_1/Documentation/Ques6_code.PNG)

### Output:

![](https://github.com/LalithChandraAttaluri/Python_ICPS/blob/master/Lab_1/Documentation/Ques6_output_1.PNG)

### Elbow Curve:
Based on the below curve it can be interpreted that K=5 will be ideal value.

![](https://github.com/LalithChandraAttaluri/Python_ICPS/blob/master/Lab_1/Documentation/ques6_output_2.PNG)

# 7. Write a program in which take an Input file, use the simple approach to summarize a text file, read the data, 
     tokenize the text into words and apply lemmatization technique on each word, find all the trigrams for the words, 
     extract the top 10 of the most repeated trigrams based on their count, find all the sentences with the most repeated 
     trigrams, extract those sentences and concatenate and print the concatenated result.
### Program Flow:
* Initially read the text from given URL.
* Scrapp the extracted content using BeautifulSoup.
* Remove all the blank lines and White spaces and write into a text file.
* Perform word and sentence tokenization.
* Perform Lemmatization.
* Extract all the trigrams.
* Extract the top 10 most repeated trigrams.
* Extract all the sentences that contains top 10 most repeated trigrams and display the most repeated sentence.
### Code:

![](https://github.com/LalithChandraAttaluri/Python_ICPS/blob/master/Lab_1/Documentation/Ques7_code.PNG)

### Output:

![](https://github.com/LalithChandraAttaluri/Python_ICPS/blob/master/Lab_1/Documentation/Ques7_output.PNG)

# 8. Create Multiple Regression by choosing a dataset of your choice. Evaluate the model using RMSE and R2.
### Program Flow:
* Import the data from the selected dataset.
* Display the total number of null values in the imported data.
* Drop the null values from the data.
* Find the top 5 most correlated variables to the target.
* Plot a heat map to find the correlation between variables.
* Split the data into training and test data.
* Fit the linear regression model for the data.
* Calculate the R square score and RMSE for the model.
* Plot the model.

### Output:
### Heat Map:

![](https://github.com/LalithChandraAttaluri/Python_ICPS/blob/master/Lab_1/Documentation/Ques8_output_1.PNG)

### Linear Regression model;

![](https://github.com/LalithChandraAttaluri/Python_ICPS/blob/master/Lab_1/Documentation/Ques8_output_2.PNG)

### R square and RMSE:

![](https://github.com/LalithChandraAttaluri/Python_ICPS/blob/master/Lab_1/Documentation/Ques8_output_3.PNG)

# Video Link:
https://www.youtube.com/watch?v=4xeQhQAf3Ks




