# ICE 8 - TensorFlow Programming for SoftMax Regression on the Mnist data set
by  Wayne Nguyen (ID:18) and Hongcheng Jiang (ID:6)


***
## 1. Write a TensorFlow program for the following Task. 
* Implement SoftMax Classification for Mnist data set.
* Report its accuracy and show the tensor board for the task.
   * Compare and Contrast Logistic versus Softmax Regression.
* Explain placeholders and feed_dict.


***
**-A. Importing Necessary Libraries in Pycharm**
![](https://github.com/waynenguyen303/big-data-cs5542/blob/master/ICP-7-documentation/ICE-7-screenshots/Interpreter.png)

*  In settings, in the Project Interpreter section, add tensor flow and numpy (add any other libraries here if needed). See ICP 2 for detailed instructions https://github.com/waynenguyen303/big-data-cs5542/wiki/ICP-In-Class-Exercise-2-(Spark-Program)

**-B. Implement TensorFlow application for Logistic and SoftMax Regression**
![](https://github.com/waynenguyen303/big-data-cs5542/blob/master/ICP-8-documentation/ICE-8-screenshots/Screenshot%20(171).png)
* Given the TensorFlow application, first train the Mnist data set model.  The model then can be tested using SoftMax and logistic regression.  Adjustment to the application and an unzipped version of the Mnist data set is needed for logistic regression.  See source code @  https://github.com/waynenguyen303/big-data-cs5542/blob/master/ICP-8-source/MNIST_SOFTMAX/mnist_test.py for implementation.

**-C. TensorFlow Board**
* Using the command shell, go to the logs folder of the TensorFlow application.  Type 'tensorboard --logdir=train' to start TensorFlow board localhost. 

![](https://github.com/waynenguyen303/big-data-cs5542/blob/master/ICP-8-documentation/ICE-8-screenshots/Screenshot%20(172).png)
* Distribution graphs of the tensors.

![](https://github.com/waynenguyen303/big-data-cs5542/blob/master/ICP-8-documentation/ICE-8-screenshots/Screenshot%20(173).png)
* Histograms of the tensors.

![](https://github.com/waynenguyen303/big-data-cs5542/blob/master/ICP-8-documentation/ICE-8-screenshots/Screenshot%20(174).png)
* Scalar graphs.  Here we can see the cross entropy of the tensors.  When tensor training is initiated, the Mnist data set starts off with a cross entropy of ~2.3 and with more training of the data set settles to ~1.6.  The lower the cross entropy the better the fit and accuracy of the data set.  Cross entropy can be used to define the loss function in machine learning and optimization.

**-D. SoftMax and Logistic Regression Results**
![](https://github.com/waynenguyen303/big-data-cs5542/blob/master/ICP-8-documentation/ICE-8-screenshots/Screenshot%20(177).png)
* Above is a console read out of the SoftMax and logistic regression accuracy.  The SoftMax accuracy is 90.87% and the logistic accuracy is 91.73%.  This makes logistic regression slightly better than Softmax regression.  This confirms its algorithms as SoftMax is a lighter, generalization version of logistic regression.  SoftMax is used for multi-class classification while logistic is used for binary classification.  One advantage of SoftMax is its execution time.  On the Mnist data set, it only took SoftMax 1.17 seconds to test the data and print out its accuracy.  Logistic regression on the other hand, took 48.57 seconds to test the data and print out its accuracy.  With this, using SoftMax regression in the real world is a faster and better choice.           

![](https://github.com/waynenguyen303/big-data-cs5542/blob/master/ICP-8-documentation/ICE-8-screenshots/Screenshot%20(169).png)
* Confusion Matrix of Mnist data set using logistic regression.  Here we can see that the most accurate number predicted is '1' with an accuracy of 98.3%, the least is number '5' with 84.5%.

![](https://github.com/waynenguyen303/big-data-cs5542/blob/master/ICP-8-documentation/ICE-8-screenshots/Screenshot%20(1601).png)
* Graphical representation of logistic regression versus SoftMax regression. In softmax regression (SMR), we replace the sigmoid logistic function by the so-called softmax function φ.

**-E. Placeholders and feed_dict**
* Placeholders in SoftMax is an object whose value you can specify only later. 
To specify values for a placeholder, you can pass in values by using a “feed dictionary” (feed_dict method). The feed_dict method will feed the data to these placeholders when running the session. When specifying operations for computation, you are telling TensorFlow how to construct a computational graph. The computational graph can have some placeholders whose values you will specify only later. When the session is ran, you are telling TensorFlow to execute the computational graph.

**Source: ** https://github.com/waynenguyen303/big-data-cs5542/tree/master/ICP-8-source/MNIST_SOFTMAX