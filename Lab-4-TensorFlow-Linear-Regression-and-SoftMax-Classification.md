# TensorFlow Linear Regression and SoftMax Classification
By Wayne Nguyen (ID:18) and Hongcheng Jiang (ID:6)


***
## 1. Implement TensorFlow linear regression with your project data set.
   * Plot training cost using Matplotlib in python.
   * Implement cross-validation (Optional)
## 2. Implement TensorFlow SoftMax classification with your project data set.
   * Report accuracy.
   * Report Tensorboard visualizations


***
**1.A-  Converting images to number array representation**   
![](https://github.com/waynenguyen303/big-data-cs5542/blob/master/Lab-4-documentation/lab-4-screenshots/Screenshot%20(314).png)
* This can be done in varies ways.  Depending on what format the number array needs to be in, there are several online web sites to convert images to a number array.  For example, the Mnist data set uses a ubyte format and images can be converted using scripts at https://github.com/gskielian/JPG-PNG-to-MNIST-NN-Format.  For this implementation, we used scripts at https://www.tensorflow.org/programmers_guide/datasets to convert images to float32 type number array.  This array now represents the images so that we can implement linear regression using tensorflow.  

**1.B- Implementation of TensorFlow Linear Regression**
* Once we have the number array representation of the training and testing images, a python script was made to utilize tesnsorflow and its algorithms.  Source @ https://github.com/waynenguyen303/big-data-cs5542/blob/master/Lab-4-source/lab4Tensor/linearReg.py
![](https://github.com/waynenguyen303/big-data-cs5542/blob/master/Lab-4-documentation/lab-4-screenshots/Screenshot%20(212).png)