# TensorFlow Linear Regression and SoftMax Classification
By Wayne Nguyen (ID:18) and Hongcheng Jiang (ID:6)


***
## 1. Implement TensorFlow linear regression with your project data set.
   * Plot training cost using Matplotlib in python.
   * Implement cross-validation (Optional)

***
**1.A-  Converting images to number array representation**   
![](https://github.com/waynenguyen303/big-data-cs5542/blob/master/Lab-4-documentation/lab-4-screenshots/Screenshot%20(314).png)
* This can be done in varies ways.  Depending on what format the number array needs to be in, there are several online web sites to convert images to a number array.  For example, the Mnist data set uses a ubyte format and images can be converted using scripts at https://github.com/gskielian/JPG-PNG-to-MNIST-NN-Format.  For this implementation, we used scripts at https://www.tensorflow.org/programmers_guide/datasets to convert images to float32 type number array.  This array now represents the images so that we can implement linear regression using tensorflow.  

**1.B- Implementation of TensorFlow Linear Regression**
![](https://github.com/waynenguyen303/big-data-cs5542/blob/master/Lab-4-documentation/lab-4-screenshots/Screenshot%20(212).png)
* Once we have the number array representation of the training and testing images, a python script was made to utilize tesnsorflow and its algorithms.  This linear regression implementation includes cost and optimizer to reduce error and improve accuracy.  Results includes absolute mean square loss difference, training and testing cost. Source @ https://github.com/waynenguyen303/big-data-cs5542/blob/master/Lab-4-source/lab4Tensor/linearReg.py

**1.C- Linear Regression Results About Cost Function**
![](https://github.com/waynenguyen303/big-data-cs5542/blob/master/Lab-4-documentation/lab-4-screenshots/Screenshot%20(318).png)
* As we can see above, Training cost = 2.096 and the Testing cost = 1.027.  The Absolute mean square loss difference = 1.018.  The cost function measures the performance of this model.  Put simply, a cost function is a measure of how wrong the model is in terms of its ability to estimate the relationship between X and Y. Here we can see that the training and test cost are pretty good with the testing cost being better.  This means there is not a lot of noise in our images.  This is because the images in our project data set is of catalog quality, has no background, or models.  The points then could only represent the feature and thus lowering the cost.

![](https://github.com/waynenguyen303/big-data-cs5542/blob/master/Lab-4-documentation/lab-4-screenshots/Screenshot%20(321).png)
* Training cost over 100 epochs.  The training cost track for the Adidas logo image stayed pretty low from the beginning at ~6 to the end at ~4.  I'm not for sure why it did not end at ~2 since that was the outputted training cost = 2.096.  Further investigation and testing of the data or code is needed.

![](https://github.com/waynenguyen303/big-data-cs5542/blob/master/Lab-4-documentation/lab-4-screenshots/Screenshot%20(319).png) 
* This is the plotted points of an Adidas logo image. It was used for the training points.  

![](https://github.com/waynenguyen303/big-data-cs5542/blob/master/Lab-4-documentation/lab-4-screenshots/Screenshot%20(320).png)
* This is the plotted points of the sports pants from the picture in section 1.A.  This was used as our testing data points.  
* As we can see here, the point dispersion is much more closely packed than the Adidas logo (red points). This visually represents that the cost function will be better on the testing image vs the training image.  

***

***
* Extra plot visualization of different apparel categories.
![](https://github.com/waynenguyen303/big-data-cs5542/blob/master/Lab-4-documentation/lab-4-screenshots/Screenshot%20(234).png)
* Plotted points of a different Adidas logo image.  Visually looks similar to the training plot.

![](https://github.com/waynenguyen303/big-data-cs5542/blob/master/Lab-4-documentation/lab-4-screenshots/Screenshot%20(241).png)   
* Plotted points of a shoe image.  

***
***

## 2. Implement TensorFlow SoftMax classification with your project data set.
   * Report accuracy.
   * Report Tensorboard visualizations

***

**2.A- Converting project data set images to Mnist format**
![](https://github.com/waynenguyen303/big-data-cs5542/blob/master/Lab-4-documentation/lab-4-screenshots/Screenshot%20(322).png)
* To implement the given TensorFlow SoftMax classification application.  Images in our project data set needed to be converted to Mnist format.  This is a ubyte format where the image size was 28 x 28 pixels.  Scripts can be implemented @ https://github.com/gskielian/JPG-PNG-to-MNIST-NN-Format to format the images. Formatted project images training folder @  https://github.com/waynenguyen303/big-data-cs5542/tree/master/Lab-4-source/JPG-PNG-to-MNIST-NN-Format-master/training-images 
* These scripts needs to be run on Linux OS and the images needs to be in the png format and not jpg.
* The formatted data set images should now be in 4 zipped files: training-images-ubyte.gz, training-labels-ubyte.gz, testing-images-ubyte.gz, and testing-labels-ubyte.gz.  We will add this to the given softmax classification instead of loading the Mnist data set.  

**2.B- Train Project Data Using SoftMax**
* To properly read the new zipped files, the readMnist.py @ https://github.com/waynenguyen303/big-data-cs5542/blob/master/Lab-4-source/MNIST_SOFTMAX/readMnist.py from tensorflow was used for its train() method.  







 