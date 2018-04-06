# TensorFlow CNN & Inception Network, Flask Web Application using Inception Model
By Wayne Nguyen (ID:18) and Hongcheng Jiang (ID:6)

***
## 1. Convolutional Neural Network (CNN) in TensorFlow
* Use a CNN in TensorFlow on the project data set.

### - A. Project Data Set Details
* The project data set used is comprised of jpeg or png images.  The images are of sports related apparel and sport logos. 
 They are of varying pixel sizes and average around 300 x 300 pixels.  The images are sub divided into ten categories: tops, bottoms, hats, shoes, watches, Nike logos, Puma logos, Adidas logos, New balance logos, and Under Armor logos.  Each category has around 100 images for training and 10 images for testing.  The images are of catalog quality which means there is little to no background or noise.

### -B. Converting Data Set to MNIST Format
* To use the given CNN application with TensorFlow, the project data set needs to be resized to 28 x 28 pixels.  The resized images then needs to be converted to an ubyte array and grouped to training or testing zipped files.  Details of how to do this conversion can be seen at https://github.com/waynenguyen303/big-data-cs5542/wiki/Lab-4-TensorFlow-Linear-Regression-and-SoftMax-Classification and scripts can be downloaded at https://github.com/gskielian/JPG-PNG-to-MNIST-NN-Format/blob/master/convert-images-to-mnist-format.py.      