# ICE 4 - Confusion Matrix and Statistics

by Wayne Nguyen (ID: 18) and Hongcheng Jiang (ID: 6)

***
### 1. Confusion Matrix Case Study
* We have a test dataset of 10 records with expected outcomes and a set of predictions. Calculate the Confusion Matrix for the below data(using code).

       Expected = [man, man, woman, man, woman, woman, woman, man, man, woman] 

       Predicted = [woman, man, woman, man, man, woman, woman, man, woman, woman]
* From the confusion matrix compute: Accuracy, Error Rate, True Positive Rate, False Positive Rate, Specificity, Precision, and Prevalence. 

***

**A. Importing a confusion matrix library and Initialization (Python)**

![](https://github.com/waynenguyen303/big-data-cs5542/blob/master/ICP-4-documentation/ICE-4-screnshots/Screenshot%20(71).png)
* For this demonstration, the "pandas_confusion" library and "BinaryConfusionMatrix" method is imported to make a confusion matrix on the expected and predicted variables.  (See ICP 2 wiki to learn how to import libraries https://github.com/waynenguyen303/big-data-cs5542/wiki/ICP-In-Class-Exercise-2-(Spark-Program))
* Since the values of the variables are binary (man, woman), the "BinaryConfusionMatrix" method is used.  If the values of the expected/predicted are more than 2, the "pandas_ml" library and the "ConfusionMatrix" method should be used instead.  
* To make the confusion matrix, simply call the method and in its parameters enter the expected and predicted variables as seen above.  With this method, we can now use the .print_stats() function to see the confusion matrix statistics that come with the method.

![](https://github.com/waynenguyen303/big-data-cs5542/blob/master/ICP-4-documentation/ICE-4-screnshots/Screenshot%20(72).png)
   * Here we can see the statistics of the confusion matrix on the expected and predicted variables.  Lots of information can be seen here like the number of True Positive (TP) = 4, True Negative (TN) = 3, Accuracy (ACC) = 0.7 and so on.
 
![](https://github.com/waynenguyen303/big-data-cs5542/blob/master/ICP-4-documentation/ICE-4-screnshots/Screenshot%20(73).png)
* Using this python line "print("\nConfusion matrix: \n%s" % con + "\n")", we can print to console the real confusion matrix.  Here the 'man' value is considered negative and the 'woman' value is considered positive.  Depending on the library used, this can be reversed and how they are printed out. 


***

**B. Manually Compute Accuracy, Error Rate, True Positive Rate, False Positive Rate, Specificity, Precision, and Prevalence.**

![](https://github.com/waynenguyen303/big-data-cs5542/blob/master/ICP-4-documentation/ICE-4-screnshots/Screenshot%20(74).png)
* Terminology: True Positive = TP, True Negative = TN, False Positive = FP, False Negative = FN 
* The accuracy is not manually calculated here but it shows that the .ACC function can be used to get the confusion matrix accuracy.  To manually get the accuracy, 'accuracy' = (TP+TN)/(TP+TN+FP+FN)  
* The Misclassification Rate or Error Rate is computed by adding all the false positive and false negative together and then dividing by the total number of values, n = (TP+TN+FP+FN). So 'error rate' = (FP+FN)/n
* For the True Positive Rate (TPR) = TP/(TP+FN)
* For the False Positive Rate (FPR) = FP/(FP+TN)
* For Specificity (TNR) = TN/(TN+FP)
* For Precision (PPV) = TP/(TP+FP)
* For Prevalence = (TP+FN)/n

![](https://github.com/waynenguyen303/big-data-cs5542/blob/master/ICP-4-documentation/ICE-4-screnshots/Screenshot%20(75).png)
* Here we can see the print out of the manually coded confusion matrix statistics as described above.  These manually coded statistics matches the automated print out when the .print_stats() function was used.  This verifies that our manually coded stats is correct.

### Source @ https://github.com/waynenguyen303/big-data-cs5542/tree/master/ICP-4-source