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

**C. Spark transformation and action**

![](https://github.com/waynenguyen303/big-data-cs5542/blob/master/ICP-2-documentation/ICE-2-screenshots/Screenshot%20(39).png)
* Once an RDD is made, the .groupBy() Spark transformation function is used here to make a dictionary of the words list by its first letter.
* The 'output' variable can be seen here printed out onto the console and shows the correct output of the above task.
* Since the 'output' variable is not an RDD anymore, the .parallelize() function is used to remake an RDD.
* Finally, the .saveAsTextFile() Spark action function is used to create a folder and save a text file of the output and its statistics.


![](https://github.com/waynenguyen303/big-data-cs5542/blob/master/ICP-2-documentation/ICE-2-screenshots/Screenshot%20(40).png) 
* Here is the screenshot of the 'output2' text file and the correct output to the above task 1.

Source @ https://github.com/waynenguyen303/big-data-cs5542/tree/master/ICP-2-source