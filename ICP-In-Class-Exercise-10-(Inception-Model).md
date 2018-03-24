# ICE 10 - Inception Model 
by  Wayne Nguyen (ID:18) and Hongcheng Jiang (ID:6)


***
## 1. Inception Model and TensorBoard
* Train the given data set (given in source code) for 100 iterations using the inception model and report accuracy. 
* Provide TensorBoard visualizations for Training, weights, loss etc. and validation.

***
## **-A. Importing Necessary Libraries in Pycharm**
![](https://github.com/waynenguyen303/big-data-cs5542/blob/master/ICP-7-documentation/ICE-7-screenshots/Interpreter.png)

*  In settings, in the Project Interpreter section, add tensorflow library, Flask (add any other libraries here if needed). See ICP 2 for detailed instructions https://github.com/waynenguyen303/big-data-cs5542/wiki/ICP-In-Class-Exercise-2-(Spark-Program)

## **-B. Implementation of Inception Model**
![](https://github.com/waynenguyen303/big-data-cs5542/blob/master/ICP-10-documentation/ICE-10-screenshots/Screenshot%20(323).png)
* Given the inception model application, change the training step variable to 100 steps. Retrain the model by executing the retrain.py script.
* To test the model, execute the label_image.py script on the given image.
* For the accuracy of the given image on 100 steps, the inception model predicted the image as a rose at 68.54%. Sunflowers came next at 17.99% and last was tulips at 13.46%.

![](https://github.com/waynenguyen303/big-data-cs5542/blob/master/ICP-10-documentation/ICE-10-screenshots/Screenshot%20(324).png)   
* To see the difference in what training step size does, we now retrain the model to 200 steps.
* This of course took a little longer to train but the accuracy improved.
* The accuracy of the image as a rose = 74.82%.  The image as a sunflower = 13.52% and as a tulip = 11.65%.
* So with this, depending on the needs of the project, we can can make the model faster but suffer from less accuracy or make the model more accurate by spending more time to make the model. 

## **-C. TensorBoard on Training data**
![](https://github.com/waynenguyen303/big-data-cs5542/blob/master/ICP-10-documentation/ICE-10-screenshots/Screenshot%20(325).png)
* When training the data set, accuracy is very good at ~90% and cross entropy is excellent at around 0.2.

![](https://github.com/waynenguyen303/big-data-cs5542/blob/master/ICP-10-documentation/ICE-10-screenshots/Screenshot%20(326).png)
* Inception model as a graph.  This is the path the data will take to get an image's accuracy.

![](https://github.com/waynenguyen303/big-data-cs5542/blob/master/ICP-10-documentation/ICE-10-screenshots/Screenshot%20(327).png)
* Distribution of the training data.

![](https://github.com/waynenguyen303/big-data-cs5542/blob/master/ICP-10-documentation/ICE-10-screenshots/Screenshot%20(328).png)
* Histogram of the training data.

## **-D. TensorBoard of Validation data**
![](https://github.com/waynenguyen303/big-data-cs5542/blob/master/ICP-10-documentation/ICE-10-screenshots/Screenshot%20(329).png)
* The validation data set accuracy is a little lower at ~88% than the training data.
* Cross entropy is a little higher than the training data at ~0.35.

 ![](https://github.com/waynenguyen303/big-data-cs5542/blob/master/ICP-10-documentation/ICE-10-screenshots/Screenshot%20(330).png)
* Distribution of validation data.

![](https://github.com/waynenguyen303/big-data-cs5542/blob/master/ICP-10-documentation/ICE-10-screenshots/Screenshot%20(331).png)
* Histogram of validation data.

**Source** https://github.com/waynenguyen303/big-data-cs5542/tree/master/ICP-10-source
