# Spark Machine Learning, Android Object Detection and Classification by APIs
By Wayne Nguyen (ID:18) and Hongcheng Jiang (ID:6)


***
## 1. Spark Machine Learning Programming
* Image classification and object detection with our project data sets.
* Handle fuzzy classification/ object detection on Naives Bayes and Random forest.
* Report the accuracy and confusion matrix obtained.     


***
*  A. Data Collection and Classification
   * For any learning algorithm, data is key.  As we advance with our knowledge of big data, the collection of good data is now becoming more time consuming and scrutiny of the these good data can affect how well any of these algorithms work.  Automation is vital but there should be well managed supervision to keep the data clean and relevant to the task.

* B.  Spark Programming of Image Features
![](https://github.com/waynenguyen303/big-data-cs5542/blob/master/Lab-3-documentation/lab-3-screeshots/Screenshot%20(26).png)
* As seen here, training images were cropped and hand picked for best clarity. Non-human pictures were also selected for the best feature extraction possible. 

![](https://github.com/waynenguyen303/big-data-cs5542/blob/master/Lab-3-documentation/lab-3-screeshots/Screenshot%20(1).png)
* Above is a code snippet of the revised feature extraction code given in class.  It was adjusted so that it can iterate thru every image in each folder for all folders and label them according to their category.  The 9 training categories where then put into one text file.  We also left each image separately to see what it does to the accuracy and confusion matrix. 

* C. Random Forest Results of the Spark feature extraction application
![](https://github.com/waynenguyen303/big-data-cs5542/blob/master/Lab-3-documentation/lab-3-screeshots/Screenshot%20(217).png)
![](https://github.com/waynenguyen303/big-data-cs5542/blob/master/Lab-3-documentation/lab-3-screeshots/Screenshot%20(219).png)
* For our data set, we choose 9 categorizes of clothing.  Adidas,coats, hats, dresses, shirts, shoes, pants, watches, and suits.  We tested 100 pictures in total but each image has a corresponding label and so here the confusion matrix only shows a 9x9 matrix.  It seams like the random forest algorithm categorized all the features into the coat section.  This gives us a very bad accuracy of 11.11%.  As we can see with the 5th and 6th images, they were ranked as a coat 51.7% and 48.5% of the time.  This could be because of how the shape of the coat is similar to shirts and suits and other dress items.

* D. Decision Tree results of the Spark feature extraction application       
![](https://github.com/waynenguyen303/big-data-cs5542/blob/master/Lab-3-documentation/lab-3-screeshots/Screenshot%20(218).png)
![](https://github.com/waynenguyen303/big-data-cs5542/blob/master/Lab-3-documentation/lab-3-screeshots/Screenshot%20(180).png)
* Wells the confusion matrix and accuracy of the decision tree algorithm did no any better than the random forest algorithm.  Both have the same accuracy of 11% and both had all there features into the coat column.  this could be understandable because they are similar algorithms but it leaves you with an unsatisfactory feeling that it should have done better.  Again its understandable that the data set was not big enough and too many of the features were too similar.  The coat has the highest accuracy out of all the categories with number 6 at 48% and number 1 with 63%.

* E. Random Forest if every image was there own ctagory
![](https://github.com/waynenguyen303/big-data-cs5542/blob/master/Lab-3-documentation/lab-3-screeshots/Screenshot%20(227).png)
* This was just for comparison if any images were closer to their real category versus there assigned number.  Alas, this feature extraction application needs some major revision if the categories are big.  With only a 1% accuracy rate, we can say that trees and forest are not well suited for this type of data extraction.    
**Source spark programming** https://github.com/waynenguyen303/big-data-cs5542/tree/master/Lab-3-source/fuzzy-classificatioin/FeatureExtraction/src/main/java
https://github.com/waynenguyen303/big-data-cs5542/tree/master/Lab-3-source/fuzzy-classificatioin/ImageClassification/src/main/scala

***

## 2. Android Object Detection Application with Clarifai API
* Image classification and object detection using Clarifai API
* Fuzzy image classificaiton though the spark API


***
* A. Android Studio and Clarifai integration
![](https://github.com/waynenguyen303/big-data-cs5542/blob/master/Lab-3-documentation/lab-3-screeshots/Screenshot%20(220).png)
![](https://github.com/waynenguyen303/big-data-cs5542/blob/master/Lab-3-documentation/lab-3-screeshots/Screenshot%20(221).png)
* Mobile technology has forever changed the world.  Almost everyone has a powerful learning machine in their hands and the willingness to share that with everyone.  This means that more and faster data is available just for the taking and with that we can make the world a better, more connected place.  
* With this application, the user can use the camera to take and save pictures or use the images they have in thier gallery to connect to the Clarifai API machine learning tool and see how accurate big data has become.  

![](https://github.com/waynenguyen303/big-data-cs5542/blob/master/Lab-3-documentation/lab-3-screeshots/Screenshot%20(222).png)
![](https://github.com/waynenguyen303/big-data-cs5542/blob/master/Lab-3-documentation/lab-3-screeshots/Screenshot%20(223).png)
![](https://github.com/waynenguyen303/big-data-cs5542/blob/master/Lab-3-documentation/lab-3-screeshots/Screenshot%20(224).png)
* Here was can see that Clarifai is pretty accurate with there feature predictions.  We have a dress at 99.5% percent, a suit at 99%, and a shirt at 98%.  That is a lot better than the 11.1% the random forest and decision tree algorithms had from above.  Although one advantage Clarifai does have is data volume.  Predictions are always better when you have millions of data points to compare and analyze.  The good thing is that even with big companies investing a lot of money for this data.  There is still no much out there and so many more ways to improve.
**Source andriod claifia** https://github.com/waynenguyen303/big-data-cs5542/tree/master/Lab-3-source/android-clarifai-spark-object%20detection/app/src/main/java/com/example/waynage7/CS5542_lab3

* B. Fuzzy Classification with Spark API
![](https://github.com/waynenguyen303/big-data-cs5542/blob/master/Lab-3-documentation/lab-3-screeshots/Screenshot%20(225).png)
![](https://github.com/waynenguyen303/big-data-cs5542/blob/master/Lab-3-documentation/lab-3-screeshots/Screenshot%20(226).png)
* For this task, we were given a spark api application.  When using the spark API as a server,do fuzzy classification and predictions on the image to see if the outcomes are as good as with the Clarifai API.  
* Having had some issues connecting to the Spark Api sever through android studio, we opted to go with ionic and AngularJs platform to connect to the spark API.  This way, we can still be able to use android in a limited but at least we dont have to deal with two technologies that are not compatible. AKKA uses a payload format that android can not handle yet.   

**Source Spark API ** https://github.com/waynenguyen303/big-data-cs5542/tree/master/Lab-3-source/spark-api-server/ImageClassification/image_classification
  
**Source All** https://github.com/waynenguyen303/big-data-cs5542/tree/master/Lab-3-source


