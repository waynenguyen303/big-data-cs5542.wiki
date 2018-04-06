# TensorFlow CNN & Inception Network, Flask Web Application using Inception Model
By Wayne Nguyen (ID:18) and Hongcheng Jiang (ID:6)

***
## 1. Convolutional Neural Network (CNN) in TensorFlow
* Use a CNN in TensorFlow on the project data set.

### A. Project Data Set Details
* The project data set used is comprised of jpeg or png images.  The images are of sports related apparel and sport logos. 
 They are of varying pixel sizes and average around 300 x 300 pixels.  The images are sub divided into ten categories: tops, bottoms, hats, shoes, watches, Nike logos, Puma logos, Adidas logos, New balance logos, and Under Armor logos.  Each category has around 100 images for training and 10 images for testing.  The images are of catalog quality which means there is little to no background or noise.

### B. Converting Data Set to MNIST Format
* To use the given CNN application with TensorFlow, the project data set needs to be resized to 28 x 28 pixels.  The resized images then needs to be converted to an ubyte array and grouped to training or testing zipped files.  Details of how to do this conversion can be seen at https://github.com/waynenguyen303/big-data-cs5542/wiki/Lab-4-TensorFlow-Linear-Regression-and-SoftMax-Classification and scripts can be downloaded at https://github.com/gskielian/JPG-PNG-to-MNIST-NN-Format/blob/master/convert-images-to-mnist-format.py.      
* **Training and Testing Images @** https://github.com/waynenguyen303/big-data-cs5542/tree/master/Lab-5-source/MNIST-format-training-images-cnn , https://github.com/waynenguyen303/big-data-cs5542/tree/master/Lab-5-source/MNIST-format-test-images-cnn
* Once the data set conversion is complete, we can now run the given CNN application with a few modifications to the script. 

![](https://github.com/waynenguyen303/big-data-cs5542/blob/master/Lab-5-documentation/lab-5-screenshots/Screenshot%20(351).png) 

### C. TensorBoard
* A log of the CNN application will be created upon execution and can be seen on the TensorBoard.

![](https://github.com/waynenguyen303/big-data-cs5542/blob/master/Lab-5-documentation/lab-5-screenshots/Screenshot%20(366).png)
* This shows the cross entropy or cost of the training data set.  For this data set, the cost is excellent at almost 0 when the CNN model is done training.  This means there is very little noise or outliers in each image category.

![](https://github.com/waynenguyen303/big-data-cs5542/blob/master/Lab-5-documentation/lab-5-screenshots/Screenshot%20(354).png)
![](https://github.com/waynenguyen303/big-data-cs5542/blob/master/Lab-5-documentation/lab-5-screenshots/Screenshot%20(355).png)
* Distribution and Histogram of the training data.

![](https://github.com/waynenguyen303/big-data-cs5542/blob/master/Lab-5-documentation/lab-5-screenshots/Screenshot%20(365).png)
* This is the graphical model of the CNN application.  This shows how the convolution layers, cost functions, optimizer, etc are being used to train our data set.

### D.  Choice of CNN Optimizer and Filter Sizes
* To evaluate this CNN model with the data set, we can choose from a variety of different optimizer and set the filter sizes according to the users need.  

![](https://github.com/waynenguyen303/big-data-cs5542/blob/master/Lab-5-documentation/lab-5-screenshots/Screenshot%20(360).png)
* Here we can see that the training accuracy goes very well and ends at 100%.  The model then uses the test images to see how well the trained CNN model fits.  Alas, for this data set the test accuracy is only 39.5%, which is considered far too low for our project needs.
* To see if we can get better accuracy, a variety of different optimizer algorithms can be chosen and executed to see which one is best for the project data set. Filter sizes also play an important role in the test accuracy.  The bigger the filter size the more accurate it will be but it will take longer to calculate.  

![](https://github.com/waynenguyen303/big-data-cs5542/blob/master/Lab-5-documentation/lab-5-screenshots/Screenshot%20(368).png) 
* This chart compares three optimizer: Adagrad, Adadelta, and Adam.  The large filter size is (32, 64, 1024) and the small filter size is (18,36, 128).
* Here we can see that the smaller filter size is around 1.5 times faster to execute than the larger filter.  Accuracy only suffers for the AdagradOptimizer and AdamOptimizer with no sports logo data.  The best optimizer to use is the AdamOptimizer.   
* This chart also shows the difference in accuracy when the data set is split with and without logos.  For the apparel only training data on the large filter, test accuracy is good at 77.50%.  This accuracy goes down to 39.51% when we added back in the sports logo.  This could be due to the fact that each logo brand has many different types of logo styles instead of one unique logo.  
* **Source @** https://github.com/waynenguyen303/big-data-cs5542/tree/master/Lab-5-source/MNIST-format-CNN

### E. Tensorboard of all Optimizers
![](https://github.com/waynenguyen303/big-data-cs5542/blob/master/Lab-5-documentation/lab-5-screenshots/Screenshot%20(361).png)
* Cost of training data per optimizer and filter size. 

![](https://github.com/waynenguyen303/big-data-cs5542/blob/master/Lab-5-documentation/lab-5-screenshots/Screenshot%20(362).png)
![](https://github.com/waynenguyen303/big-data-cs5542/blob/master/Lab-5-documentation/lab-5-screenshots/Screenshot%20(363).png)
* Distribution and histogram across all optimizer and filter sizes.
* **TensorBoard logs @** https://github.com/waynenguyen303/big-data-cs5542/tree/master/Lab-5-source/MNIST-format-CNN/data/logs

***
## 2. Inception Model in TensorFlow
* Use Inception Model on the project data set.

### A. Train Project Data Set using the Inception Model
![](https://github.com/waynenguyen303/big-data-cs5542/blob/master/Lab-5-documentation/lab-5-screenshots/Screenshot%20(369).png)
* Given the Inception application, in the retrain.py script, place the data set into the necessary folders and in the output_labels.txt write all the data category (one per line).  Change directory path as needed.
* Once setup is done, execution of the retain.py script will make bottleneck text of the images, logs of the training/validation to view in TensorBoard, and the output_graph.pb file. 
* Here we can see that the cross entropy at step 199 is 0.440388, validation accuracy = 80.04%, training accuracy = 90.04%.  The final test accuracy = 89.9%.  This is for a step size of 200.  The bigger the step size the better its accuracy, but of course the longer it takes to train the data.

![](https://github.com/waynenguyen303/big-data-cs5542/blob/master/Lab-5-documentation/lab-5-screenshots/Screenshot%20(377).png)  
* To compare accuracies, the step size is lowered to 100 steps.  This of course took less time to execute than the one above with a step size of 200.  The cross entropy is 0.715281 which is worse but still good for the project data set.  Validation accuracy = 86.0%, training accuracy = 87.0%, and final test accuracy = 88.4%.  This is all a little bit lower than the one with a step size of 200.  For the execution time saved to make this model, this setting would be used since the accuracy only suffers slightly when compared to the time saved.      

### B. TensorBoard of Inception Model
![](https://github.com/waynenguyen303/big-data-cs5542/blob/master/Lab-5-documentation/lab-5-screenshots/Screenshot%20(370).png) 
* Cross entropy (cost) and accuracy of training data.

![](https://github.com/waynenguyen303/big-data-cs5542/blob/master/Lab-5-documentation/lab-5-screenshots/Screenshot%20(371).png)
* Graphical model of the Inception method.

![](https://github.com/waynenguyen303/big-data-cs5542/blob/master/Lab-5-documentation/lab-5-screenshots/Screenshot%20(372).png)
![](https://github.com/waynenguyen303/big-data-cs5542/blob/master/Lab-5-documentation/lab-5-screenshots/Screenshot%20(373).png)
* Distribution and histogram of training data.

![](https://github.com/waynenguyen303/big-data-cs5542/blob/master/Lab-5-documentation/lab-5-screenshots/Screenshot%20(374).png)
![](https://github.com/waynenguyen303/big-data-cs5542/blob/master/Lab-5-documentation/lab-5-screenshots/Screenshot%20(375).png)
![](https://github.com/waynenguyen303/big-data-cs5542/blob/master/Lab-5-documentation/lab-5-screenshots/Screenshot%20(376).png)
* The above three images are the TensorBoard of the validation data.

### C. Testing Inception Model
![](https://github.com/waynenguyen303/big-data-cs5542/blob/master/Lab-5-documentation/lab-5-screenshots/Screenshot%20(378).png)
* Given the label_image.py script, insert a test image and execute the program to see how well the Inception model can classify the image.
* Here we can see that the Inception model does very well to classify this image as a hat at 80.12%.  It also classify the next highest category as a Nike logo at 4.2%.  These are great results and looks very promising.  The accuracy alone proves this model is a better fit than the CNN model and will be used for the project.  Also since the accuracy rate is normalized over the 10 categories, the order in which the inception model gives us back as the results is more important than the accuracy rate.  This means we can hopefully use the first 2 results back for our recommendation system instead of just the first result.

![](https://github.com/waynenguyen303/big-data-cs5542/blob/master/Lab-5-documentation/lab-5-screenshots/Screenshot%20(379).png)  
* The model classify this image as tops at 69.75% then an Under Armor logo at 8.2%.  The tops classification is correct but not the logo classification.  The right Nike logo classification came in 5th.

![](https://github.com/waynenguyen303/big-data-cs5542/blob/master/Lab-5-documentation/lab-5-screenshots/Screenshot%20(380).png)
* The model classify this image as a watch at 73.17% then Nike logo at 4.44%.  Again the watch classification is correct but not the logo classification.  
* So upon further review, this Inception model works very well for the project data set but only the first result can be used with confidence to classify the image.  To get the logo correct with confidence, another algorithm needs to be considered or split the data into two primary sets of apparel and logo.  With this, the inception model can be ran twice, once for the apparel classification and once again for the logo classification.  

* **Source @** https://github.com/waynenguyen303/big-data-cs5542/tree/master/Lab-5-source/RetrainInceptionFinalLayer-sports_data

***
## 3. Flask Web Application using Inception Model
* Use FLASK for creating Web Application of the project data set

### A. Flask Implementation
* To run Flask in the Windows OS, 
   * First, install a virtual machine using the command line: pip install virtualenv
   * Second, install Flask: pip install flask
   * Third, in your IDE, configure and install a virtualization package in your project.  For Pycharm it creates a 'venv' folder in your project.
   * Forth, using the command console, go into the venv/Scripts folder and run the activate.exe file.  This will start the virtual environment in the command console.
   * Fifth, go to the correct folder in the command console and set the FLASK_APP to the correct script to run. In this case: set FLASK_APP=image_label.py
   * Sixth, to start the flask application enter: flask run

### B. Flask Web Application Results
* Given the flask application, change the output_graph.pb file and output_labels.txt file to the project data's corresponding files that was made with the Inception model training.  Change any images to the ones you want to predict.
 
![](https://github.com/waynenguyen303/big-data-cs5542/blob/master/Lab-5-documentation/lab-5-screenshots/Screenshot%20(381).png)
* With this web application, we now have a way for clients to use and test the model.  Since we are still using the inception model, the predicted results are almost always correct. Here the web application predicted the image as a hat.  On the console, we can see that it predicted this image as a hat at 78.19% then Under Armor logo at 5.8%.

![](https://github.com/waynenguyen303/big-data-cs5542/blob/master/Lab-5-documentation/lab-5-screenshots/Screenshot%20(382).png)     
* Predicted this image as an Adidas logo at 39.18%.

![](https://github.com/waynenguyen303/big-data-cs5542/blob/master/Lab-5-documentation/lab-5-screenshots/Screenshot%20(383).png)
* Predicted this image as a shoe at 71.3% then New Balance logo at 14.9%.

![](https://github.com/waynenguyen303/big-data-cs5542/blob/master/Lab-5-documentation/lab-5-screenshots/Screenshot%20(384).png)
* Predicted this image as a watch at 85.5% but the next result says it was a Nike logo.

![](https://github.com/waynenguyen303/big-data-cs5542/blob/master/Lab-5-documentation/lab-5-screenshots/Screenshot%20(385).png)
* Predicted this image as a top at 64.3% but the next result says it was an Under Armor logo

* Overall, the web application did very well the predict these images.  More work needs to be done to classify the logos within the image.  

* **Source @** https://github.com/waynenguyen303/big-data-cs5542/tree/master/Lab-5-source/tensorflow-cnn-web-sports_data




