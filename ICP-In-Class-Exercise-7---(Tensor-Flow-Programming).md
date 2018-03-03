# ICE 7 - Tensor Flow Programming
by  Wayne Nguyen (ID:18) and Hongcheng Jiang (ID:6)


***
## 1. Write a Tensor Flow program for the following Task.
* Implement Linear Regression for the given data 
       
      trX = np.linespace(0,10,100)
      trY = 4*trX+6

* report its 
   * a. Training cost
   * b. Testing cost 
   * c. Absolute Mean Square Loss Difference.

***
**-A. Setting Project Interpreter**
![](https://github.com/waynenguyen303/big-data-cs5542/blob/master/ICP-7-documentation/ICE-7-screenshots/Interpreter.png)

*  We need to change the Project Interpreter to python.exe of Anaconda3. Beside, we need add tensor flow and numpy. 

**-B. Implement Tensor Flow Program with and without noise**
![](https://github.com/waynenguyen303/big-data-cs5542/blob/master/ICP-7-documentation/ICE-7-screenshots/Screenshot%20(154).png)

* Without noise, replace the trX and trY variable to the new values. Delete or comment out the old values as sen above.
   * The training cost = 5.4397777e-08 W = 4.0000577 b= 5.999428
   * The testing cost = 1.5344616
   * Absolute Mean Square Loss Difference = 1.5344616

![](https://github.com/waynenguyen303/big-data-cs5542/blob/master/ICP-7-documentation/ICE-7-screenshots/Screenshot%20(155).png)
* With Noise.
   * The training cost = 5.753089e-06 W = 4.000593 b= 5.9938307
   * The testing cost = 3.916241
   * Absolute Mean Square Loss Difference = 3.9162352


**Source given** https://github.com/waynenguyen303/big-data-cs5542/blob/master/ICP-7-source/LinearRegression.py



