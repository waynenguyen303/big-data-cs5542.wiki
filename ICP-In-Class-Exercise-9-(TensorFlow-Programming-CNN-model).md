# ICE 9 - TensorFlow Programming for CNN modeling on the Mnist data set
by  Wayne Nguyen (ID:18) and Hongcheng Jiang (ID:6)


***
## 1. Write a TensorFlow program that implements CNN modeling on the Mnist data set
* Train CNN model using different optimizers and compare their results.
* Change the configuration of the CNN model. Use filter size 16,36 and 128 . Report the results.
* Show the tensor board of the tasks.


***
### **-A. Importing Necessary Libraries in Pycharm**

![](https://github.com/waynenguyen303/big-data-cs5542/blob/master/ICP-7-documentation/ICE-7-screenshots/Interpreter.png)

*  In settings, in the Project Interpreter section, add tensor flow library (add any other libraries here if needed). See ICP 2 for detailed instructions https://github.com/waynenguyen303/big-data-cs5542/wiki/ICP-In-Class-Exercise-2-(Spark-Program)

### **-B. Implement TensorFlow application for CNN modeling**

### **AdamOptimizer()**
![](https://github.com/waynenguyen303/big-data-cs5542/blob/master/ICP-9-documentation/ICE-9-screenshots/adamoptimizer/Screenshot%20(235).png)
* Given the TensorFlow application for CNN modeling, download the Mnist data set if it is not included in the application at https://www.tensorflow.org/versions/r1.1/get_started/mnist/beginners.  Adjust the application if needed and run the application with the AdamOptimizer() method as high lighted in blue.  
* The AdamOptimizer's accuracy is 94.55%.  Time to make the CNN model is 99.879 seconds.

![](https://github.com/waynenguyen303/big-data-cs5542/blob/master/ICP-9-documentation/ICE-9-screenshots/adamoptimizer/Screenshot%20(233).png)
* Graphical model of the applications testing and training algorithm and CNN model.
* This graphical model is the same for all different CNN models used in this ICP.

![](https://github.com/waynenguyen303/big-data-cs5542/blob/master/ICP-9-documentation/ICE-9-screenshots/adamoptimizer/Screenshot%20(236).png) 
* Cross entropy of the AdamOptimizer() method.  This shows the cross entropy is very good and low at under 1.

![](https://github.com/waynenguyen303/big-data-cs5542/blob/master/ICP-9-documentation/ICE-9-screenshots/adamoptimizer/Screenshot%20(237).png)
* AdamOptimizer() Cross entropy distribution graph.  Again very good and low at under 1.

![](https://github.com/waynenguyen303/big-data-cs5542/blob/master/ICP-9-documentation/ICE-9-screenshots/adamoptimizer/Screenshot%20(238).png)
* AdamOptimizer() Cross entropy histogram graph.

### AdagradOptimizer()
![](https://github.com/waynenguyen303/big-data-cs5542/blob/master/ICP-9-documentation/ICE-9-screenshots/adagradoptimizer/Screenshot%20(239).png)
* Now using the AdagradOptimizer() method -high lighted in blue-, the test accuracy is only at 50.19% and the time it took to run this method is 82.197 seconds.

![](https://github.com/waynenguyen303/big-data-cs5542/blob/master/ICP-9-documentation/ICE-9-screenshots/adagradoptimizer/Screenshot%20(242).png)
* The AdagradOptimizer() is the top line compared to the AdamOptimizer() -bottom line-.  As we can see, the AdagradOptimizer's cross entropy is worse than the AdamOptimizer.  

![](https://github.com/waynenguyen303/big-data-cs5542/blob/master/ICP-9-documentation/ICE-9-screenshots/adagradoptimizer/Screenshot%20(243).png) 
* Cross entropy distribution.  The top line is the AdagradOptimizer and the bottom is the AdamOptimizer.  Again the lower the cross entropy the better.

![](https://github.com/waynenguyen303/big-data-cs5542/blob/master/ICP-9-documentation/ICE-9-screenshots/adagradoptimizer/Screenshot%20(240).png)
* Histogram graphs of both the optimizers.

### AdadeltaOptimizer()
![](https://github.com/waynenguyen303/big-data-cs5542/blob/master/ICP-9-documentation/ICE-9-screenshots/adadeltaoptomizer/Screenshot%20(244).png)
* Now using the AdadeltaOptimizer() method -high lighted in blue-, the test accuracy is only at 9.74% and the time it took to run this method is 81.894 seconds.  This is by far the worst of the optimizer for the Mnist data set.

![](https://github.com/waynenguyen303/big-data-cs5542/blob/master/ICP-9-documentation/ICE-9-screenshots/adadeltaoptomizer/Screenshot%20(245).png)
* Cross entrpoy graph.  The AdadeltaOptimizer() is the top line with the worst cross entropy.

![](https://github.com/waynenguyen303/big-data-cs5542/blob/master/ICP-9-documentation/ICE-9-screenshots/adadeltaoptomizer/Screenshot%20(246).png)
* The AdadeltaOptimizer() is the top line and again has the worst showing numbers at around 10.

![](https://github.com/waynenguyen303/big-data-cs5542/blob/master/ICP-9-documentation/ICE-9-screenshots/adadeltaoptomizer/Screenshot%20(247).png)
* Histogram graph of all 3 optimizers.

**Overall, the AdamOptimizer() did the best at 94.55% test accuracy.  It ran a bit slower than the other optimizer's but its dominating accuracy score made it the optimizer of choice for the Mnist data set.**

### **-C. Change the configuration of the CNN model. Use filter size 16,36 and 128.**

### **AdamOptimizer()**



