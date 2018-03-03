# ICE 7 - Tensor Flow Programming
by  Wayne Nguyen (ID:18) and Hongcheng Jiang (ID:6)


***
## 1. Write a Tensor Flow program for the following Task.
* Implement Linear Regression for the given data 
       
      trX = np.linspace(0,10,100)
      trY = 4*trX+6

* report its 
   * a. Training cost
   * b. Testing cost 
   * c. Absolute Mean Square Loss Difference.

***
**-A. Setting Project Interpreter for Pycharm**
![](https://github.com/waynenguyen303/big-data-cs5542/blob/master/ICP-7-documentation/ICE-7-screenshots/Interpreter.png)

*  In the settings, in the Project Interpreter, add tensor flow and numpy. See ICP 2 for detailed instructions https://github.com/waynenguyen303/big-data-cs5542/wiki/ICP-In-Class-Exercise-2-(Spark-Program)

**-B. Implement Tensor Flow Program with and without noise**
![](https://github.com/waynenguyen303/big-data-cs5542/blob/master/ICP-7-documentation/ICE-7-screenshots/Screenshot%20(154).png)

* Without noise, replace the trX and trY variable to the new values. Delete or comment out the old values as seen above.
   * The training cost = 5.4397777e-08 W = 4.0000577 b= 5.999428
   * The testing cost = 1.5344616
   * Absolute Mean Square Loss Difference = 1.5344616

![](https://github.com/waynenguyen303/big-data-cs5542/blob/master/ICP-7-documentation/ICE-7-screenshots/Screenshot%20(155).png)
* With Noise.
   * The training cost = 5.753089e-06 W = 4.000593 b= 5.9938307
   * The testing cost = 3.916241
   * Absolute Mean Square Loss Difference = 3.9162352

**-C. Results**
* Pretty simple results here.  The lower the training and test cost the better the better the fit between the X input (trX) and the true Y (trY).  This is the done by measuring the difference or entropy of the values and getting the cost.  Here we can see that without noise the training and test cost is lower than with noise.  The absolute mean square loss difference is just the error rate between the input X value and the true Y values.  Again the lower the error rate the better the fit.  Of course if the cost and error rate is 0, the fit is too perfect and reevaluation of the code or input values needs to be considered.


**Source given** https://github.com/waynenguyen303/big-data-cs5542/blob/master/ICP-7-source/LinearRegression.py



