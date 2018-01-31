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

### - B. Making an RDD and Transform it