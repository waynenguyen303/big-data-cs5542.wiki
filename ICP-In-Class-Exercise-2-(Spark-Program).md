# ICE 2 - Spark Programming
By Wayne Nguyen (ID:18) and Hongcheng (ID:6)

***

### 1. Write a spark program to group the words in a given text file based on their starting letters.
![](https://github.com/waynenguyen303/big-data-cs5542/blob/master/ICP-2-documentation/ICE-2-screenshots/Screenshot%20(37).png)

**A. PySpark installation**

![](https://github.com/waynenguyen303/big-data-cs5542/blob/master/Lab-1-documentation/lab-1-screenshots/Screenshot%20(19).png)
* Using the Pycharm IDE, the pyspark library needs to be installed through the project interpreter.
* If the user is using the Windows OS, the Hadoop_Home path directory needs to be set to the winutils.exe file for spark to run.

**B. Initialize pyspark and make an RDD from an input file**
![](https://github.com/waynenguyen303/big-data-cs5542/blob/master/ICP-2-documentation/ICE-2-screenshots/Screenshot%20(38).png)
* Import SparkContext and SparkConf from pyspark to enable the libarary.  The user then needs to initialize the SparkContext. Here it is set to the variable 'sc'.  
* The .textFile() Spark function is used to create an RDD of the input.txt file.  
* The .flatMap() Spark transformation function is used here to group individual words into a one layer list of words by splitting the input.txt file on the space character. 