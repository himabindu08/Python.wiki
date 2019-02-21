### Name: Himabindu Vatsavayi
### Class id: 41

### Python Deep Learning In Class Programming -4

# Task-1:

Step by step procedure how code is built:

1. First we implemented Naive Bayes theorem(based on probability) with the help of dataset(iris) provided.
2. Certain packages which are required to serve the theorem has been installed from packages
3. Particular data set is downloaded and read to serve the task. 
4. Data is split into training and testing data using train_test_split method where test size=0.33 includes that percentage of data is taken for analysis. 

Cross Validation:

 Cross validation(say binomial, gaussian,multi nomial based on the requirement) and for test part multinomial funtion is applied on training data. Later predict function is used to predict values and model test is done for testing data and accuracy score is found out. 

### CODE:

![](https://github.com/himabindu08/Python/blob/master/ICP4/images/1.JPG)

### OUTPUT:

![](https://github.com/himabindu08/Python/blob/master/ICP4/images/2.JPG)

The accuaracy is 0.9



# Task 2

All the required packages are imported and downloaded dataset is read and given to the variable named iris. Using train_test_split method given data is divided into training and testing data. 

### CODE

![](https://github.com/himabindu08/Python/blob/master/ICP4/images/3.JPG)

Using linear SVM model hence kernel is given as linear and evaluating the model based on training and testing part. 

![](https://github.com/himabindu08/Python/blob/master/ICP4/images/4.JPG)

### OUTPUT

![](https://github.com/himabindu08/Python/blob/master/ICP4/images/5.JPG)

# TASK-3

After data is loaded and split into training and testing part model is done on training part. On that implemented svm 
model on training data we predict and find out accuracy score for testing data. 

### CODE:

![](https://github.com/himabindu08/Python/blob/master/ICP4/images/6.JPG)

### OUTPUT:

![](https://github.com/himabindu08/Python/blob/master/ICP4/images/7.JPG)

In comparision rbf kernel svm is always MORE ACCURATE than linear SVM

Using the Occam’s Razor  principle, prefer the simplest solution to your problem. Linear SVM is much faster to train that a nonlinear (like the RBF kernel), so the performance can greatly improve. If your data has already lots of features, or you know that it’s linearly separable, most of the times there’s no reason to use non linear kernels.

However, if you analyze the performance of the linear case and the cross validation error isn’t low as you wanted, try the non linear kernels. The kernel trick in SVMs just maps the features of your dataset to a higher dimension space where the data is linearly separable.The iris data is having lot of features so RBF kernel is having high accuracy





