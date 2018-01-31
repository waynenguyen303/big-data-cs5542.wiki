# Spark Transformations & Actions, Github, and Zenhub Demo
By Wayne Nguyen (Id: 18) and Hongcheng Jiang (ID: 6)
***
## 1. Spark Transformations & Actions in SCALA and PYTHON
* Download the Movielens dataset from https://grouplens.org/datasets/movielens/100k/
* Use the u.data file and write a Spark program to find the users who have rated more than 25 items.
  * This is a tab separated list of "user id | item id | rating | timestamp".

### - A. Initialize Spark
![](https://github.com/waynenguyen303/big-data-cs5542/blob/master/Lab-1-documentation/lab-1-screenshots/Screenshot%20(15).png)
* If you are using IntelliJ and Scala, the spark library dependencies has to be set in the build.sbt file

![](https://github.com/waynenguyen303/big-data-cs5542/blob/master/Lab-1-documentation/lab-1-screenshots/Screenshot%20(19).png)
* If you are using Pycharm and Python, the pyspark library has to be installed through settings -> project interpreter

![](https://github.com/waynenguyen303/big-data-cs5542/blob/master/Lab-1-documentation/lab-1-screenshots/Screenshot%20(16).png)
* The above code snippet shows how to import the SparkContext, SparkConf and to initialize the Spark library in SCALA
* For Windows users, if the Hadoop_Home path is not set in your environment parameters, it needs to be set by code or through the system environments to the winutils.exe file
       
![](https://github.com/waynenguyen303/big-data-cs5542/blob/master/Lab-1-documentation/lab-1-screenshots/Screenshot%20(17).png)
* The above code snippet shows how to initialize Spark in Python, again the user will need to set the Hadoop_home path to winutils.exe for Windows users.

### - B. Making an RDD and Spark Transformations
![](https://github.com/waynenguyen303/big-data-cs5542/blob/master/Lab-1-documentation/lab-1-screenshots/Screenshot%20(22).png)
* The above screenshot shows the code snippet of the .textFile() function to make an RDD in SCALA.  To transform the data, the .groupByKey() function is used to group the userId's to a list of movieID they have ranked.  The .filter() function is used to eliminate any userId/movie-list that did not rank above 25 movies.  A print out of the userId and the number of movies they have ranked can be seen here.  

![](https://github.com/waynenguyen303/big-data-cs5542/blob/master/Lab-1-documentation/lab-1-screenshots/Screenshot%20(23).png)
* The above screenshot shows the same logic and functions but coded in Python.

### - C. Spark Action(s)
![](https://github.com/waynenguyen303/big-data-cs5542/blob/master/Lab-1-documentation/lab-1-screenshots/Screenshot%20(26).png)
* The above code snippet shows the .saveAsTextFile() function Spark action (other actions can be performed like .count(), .take() ).  This is the same for SCALA or Python.

![](https://github.com/waynenguyen303/big-data-cs5542/blob/master/Lab-1-documentation/lab-1-screenshots/Screenshot%20(27).png)
* The .saveAsTextFile() function makes a folder and puts all the data as a text file as seen here.

### - D. Results
* So with the use of Spark, there are 943 unique userId's in the u.data file.  After filtering out the userIds that did not rank at least 26 movies (itemID), there are 806 userIds left that did meet this criteria.  The source code and output can be seen @  https://github.com/waynenguyen303/big-data-cs5542/tree/master/Lab-1-source

***


## 2. Create a GitHub Account  
### - A. Create a source and documentation folder for the above question 1.
![](https://github.com/waynenguyen303/big-data-cs5542/blob/master/Lab-1-documentation/lab-1-screenshots/Screenshot%20(28).png)
* Lab-1-source and Lab-1-documentation folders seen here in the Github website

![](https://github.com/waynenguyen303/big-data-cs5542/blob/master/Lab-1-documentation/lab-1-screenshots/Screenshot%20(29).png) 
* Data can be synced using the Github desktop application.


***


## 3. Create a ZenHub Tool Account
### - A. Create a board, 3 milestones, at least 5 issues and show the analytics graph.
![](https://github.com/waynenguyen303/big-data-cs5542/blob/master/Lab-1-documentation/lab-1-screenshots/Screenshot%20(30).png)
* ZenHub board showing 7 issues with 3 milstones

![](https://github.com/waynenguyen303/big-data-cs5542/blob/master/Lab-1-documentation/lab-1-screenshots/Screenshot%20(31).png)
* Burn down shot of first milestone.

![](https://github.com/waynenguyen303/big-data-cs5542/blob/master/Lab-1-documentation/lab-1-screenshots/Screenshot%20(32).png)
* Burn down shot of second milestone.

![](https://github.com/waynenguyen303/big-data-cs5542/blob/master/Lab-1-documentation/lab-1-screenshots/Screenshot%20(33).png)
* Burn down shot of third milestone.

### Source @ https://github.com/waynenguyen303/big-data-cs5542/tree/master/Lab-1-source