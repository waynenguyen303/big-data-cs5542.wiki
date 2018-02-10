# ICE 4 - Confusion Matrix and Statistics

by Wayne Nguyen (ID: 18) and Hongcheng Jiang (ID: 6)

***
### 1. Confusion Matrix Case Study
* We have a test dataset of 10 records with expected outcomes and a set of predictions. Calculate the Confusion Matrix for the below data(using code).

       Expected = [man,woman,man,man,woman,woman,man,man,woman,man] 

       Predicted = [woman,woman,woman,woman,man,man,man,woman,woman,woman]
* From the confusion matrix compute: Accuracy, Error Rate, True Positive Rate, False Positive Rate, Specificity, Precision, and Prevalence. 

**A. Importing a confusion matrix library and Initialization (Python)**
![](https://github.com/waynenguyen303/big-data-cs5542/blob/master/ICP-4-documentation/ICE-4-screnshots/Screenshot%20(71).png)
* For this demonstration, the "pandas_confusion" library and "BinaryConfusionMatrix" method is imported to make a confusion matrix on the expected and predicted variables.  (See ICP 2 wiki to learn how to import libraries https://github.com/waynenguyen303/big-data-cs5542/wiki/ICP-In-Class-Exercise-2-(Spark-Program))
* Since the values of the variables are binary (man, woman), the "BinaryConfusionMatrix" method is used.  If the values of the expected/predicted are more than 2, the "pandas-ml" library and the "ConfusionMatrix" method should be used instead.  
