# Spark Machine Learning, Android Object Detection and Classification by APIs
By Wayne Nguyen (ID:18) and Hongcheng Jiang (ID:6)


***
## 1. Spark Machine Learning Programming
* Image classification and object detection with our project data sets.
* Handlw fuzzy classification/ object detection on Naives Bayes and Random forest.
* Report the accuracy and confusion matrix obtained.     


***
*  A. Data Collection and Classification
   * For any learning algorithm, data is key.  As we advance with our knowledge of big data, the collection of good data is now becoming more time consuming and scrutiny of the these good data can affect how well any of these algorithms work.  Automation is vital but there should be well managed supervision to keep the data clean and relevant to the task.

* B.  Spark Programming of Image Features
![](https://github.com/waynenguyen303/big-data-cs5542/blob/master/Lab-3-documentation/lab-3-screeshots/Screenshot%20(26).png)
* As seen here, training images were cropped and hand picked for best clarity. Non-human pictures were also selected for the best feature extraction possible. 

![](https://github.com/waynenguyen303/big-data-cs5542/blob/master/Lab-3-documentation/lab-3-screeshots/Screenshot%20(1).png)
* Above is a code snippet of the revised feature extraction code given in class.  It was adjusted so that it can iterate thru every image in each folder for all folders and label them according to their category.  The 10 training categories where then put into one text file.  We also left each image separately to see what it does to the accuracy and confusion matrix. 



