# ICE 3 - Linear Regression and K-Means
By Wayne Nguyen (ID:18) and Hongcheng Jiang (ID:6)

***
### 1. Linear Regression in Python
* Implement Linear Regression Model on provided 3D Road Network (North Jutland, Denmark) Data Set. https://umkc.box.com/s/82tetnw6ob9of7iuuchxj1p9u1srk95l
   * Build the model using 50 iterations
   * Split data into 70% training and 30% testing
   * Report Training Mean Square Error and Test Mean Square Error

**A. Import Linear Regression library and Parse Data**

![](https://github.com/waynenguyen303/big-data-cs5542/blob/master/ICP-3-documentation/ICE-3-screenshots/Screenshot%20(47).png)
* See ICP 2 on how to configure Spark https://github.com/waynenguyen303/big-data-cs5542/wiki/ICP-In-Class-Exercise-2-(Spark-Program)
* Import the pyspark.millab library to use the linear regression and LabelPoints functions
* The 3D Road Network Data Set is formatted as: MapId, Longitude, Latitude, Altitude
* First, initialize spark.  Then to parse the data correctly. Create the parse_point function to split the data by its commas and then using the LabelPoint() function to relate which column is the label and which ones is the features.
* Using the .textFile() function to load the data as an RDD, use the .map() function and parse_point function to parse the data.

![](https://github.com/waynenguyen303/big-data-cs5542/blob/master/ICP-3-documentation/ICE-3-screenshots/Screenshot%20(49).png) 
* A print out of the parsed data can be seen here in the console

**B. Split data to Training and Test sets, Make a model, Get MSE**

![](https://github.com/waynenguyen303/big-data-cs5542/blob/master/ICP-3-documentation/ICE-3-screenshots/Screenshot%20(51).png)
* To split the data into random training and test sets, the .randomSplit() function is used to get 70% training dataset and 30% test dataset from the parsed data.
* Next, to make the linear regression model, the .LinearRegressionWithSGD() function is used on the training and test data set with iterations set at 50 and step set as 0.000001. 
* The linear regression model .predict() function can now be used to predict the if the label has any relationship to the features.
* Finally, the MSE can be calculated by using the MSE formaula provided by the Apache Spark website @ https://spark.apache.org/docs/2.2.0/mllib-linear-methods.html 

**C. Results**
* As we can see here the MSE for the Training set is 1.764719..e+16 and MSE for Test set is 1.7779..e+16.  These are very huge numbers yet the Training and Test set MSE are very close to each other.  This means that the labeled column value has no meaning towards the values of the feature columns. Yet the data for the training and test set are similar for linear regression predictions.
* To make sure that the code is correct, the lspa.data set is ran to see if the MSE becomes more reasonable.
![](https://github.com/waynenguyen303/big-data-cs5542/blob/master/ICP-3-documentation/ICE-3-screenshots/Screenshot%20(52).png) 
* Using the same code but now the lspa.data dataset, We can see that the training MSE is 7.4442.. and Test MSE is 7.4659..
* This is a more reasonable MSE and shows that the code is correct.
* Python Source code @ https://github.com/waynenguyen303/big-data-cs5542/tree/master/ICP-3-source/ICE-3-python
* Scala Source Code @ https://github.com/waynenguyen303/big-data-cs5542/tree/master/ICP-3-source/ICE-3-scala/src/main/scala

***
### 2. K-Means Clustering in Scala
* Implement K-Mean Clustering on provided 3D Road Network (North Jutland, Denmark) Data Set. https://umkc.box.com/s/82tetnw6ob9of7iuuchxj1p9u1srk95l
   * Cluster the data into 3 and 4 classes
   * Evaluate clustering by computing Within Set Sum of Squared Errors, Compare results

**A. Importing mllib library and Initialize Spark**

![](https://github.com/waynenguyen303/big-data-cs5542/blob/master/ICP-3-documentation/ICE-3-screenshots/Screenshot%20(54).png)
* Import the appropriate libraries to use the KMeans functions.  Be sure to add the correct library dependencies in the build.sbt file.  See ICP 2 for instructions.
* Again, initialize spark.

**B. Parse data, make KMeans model per value of cluster, WSSSE**

![](https://github.com/waynenguyen303/big-data-cs5542/blob/master/ICP-3-documentation/ICE-3-screenshots/Screenshot%20(56).png)
* First we load the file to make an RDD and then split the RDD on the comma character and use the .dense() function to format the data into the correct KMeans format.
* Next, the values for the clusters and iterations are set.  Then the KMeans.train() function is used to make the model.
* The Within set sum squared error(WSSSE) can be calculated by using the .computeCost() function.
* Print to console the results or save to file.

**C. Results**

![](https://github.com/waynenguyen303/big-data-cs5542/blob/master/ICP-3-documentation/ICE-3-screenshots/Screenshot%20(58).png)
* Results for 3 clusters and its console print out

![](https://github.com/waynenguyen303/big-data-cs5542/blob/master/ICP-3-documentation/ICE-3-screenshots/Screenshot%20(57).png)
* Results for 4 clusters and its console print out

As we can see here with these two results page, the WSSSE for 3 clusers is 8.58246..e+14 and the WSSSE for 4 clusters is 6.55128.e+14.  This means that both errors for this data set is very huge but the 4 clusters error is better than 3 clusters making it a better fit for the data.  Again, for the large WSSSE values, this could mean that the labeled value has no relationship to the feature values. As for the console print out, we can see which cluster the data row is being used in by its last number ([1.44552912E8,9.3498486,56.7408757,17.0527715677876],1) <-- .

![](https://github.com/waynenguyen303/big-data-cs5542/blob/master/ICP-3-documentation/ICE-3-screenshots/Screenshot%20(59).png)
* Again since the WSSSE numbers were so huge, the kmeans_data.txt data set was used provided by the TA to ensure that our coding was correct.
* As you can see here the WSSSE is 0.0749999.. at 3 clusters and 50 iterations.  This makes the WSSSE more reasonable and ensures that our coding was done correctly.
* Scala Source @ https://github.com/waynenguyen303/big-data-cs5542/tree/master/ICP-3-source/ICE-3-scala/src/main/scala
* Python Source @ https://github.com/waynenguyen303/big-data-cs5542/tree/master/ICP-3-source/ICE-3-python

Source Code @ https://github.com/waynenguyen303/big-data-cs5542/tree/master/ICP-3-source