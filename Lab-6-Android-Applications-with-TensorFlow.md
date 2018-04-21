# Android Applications with TensorFlow Lite, TensorFlow REST API, and Spark API
By Wayne Nguyen (ID:18) and Hongcheng Jiang (ID:6)

***
## 1. Image classification (fuzzy) and object detection through the Spark API
* Fuzzy classification is the process of grouping elements into a fuzzy set whose membership function is defined by the truth value of a fuzzy propositional function (Wikipedia).
* Fuzzy logic controllers (FLC's) have the following advantages over the conventional controllers:

   * simplicity and flexibility
   * can handle problems with imprecise and incomplete data
   * can model nonlinear functions of arbitrary complexity
   * cheaper to develop,
   * cover a wider range of operating conditions,
   * more readily customizable in natural language terms.
   * A self-organizing fuzzy controller can automatically refine an initial approximate set of fuzzy rule
* Still unable to implement Spark API on android
   * See Lab 3 Spark API wiki @ https://github.com/waynenguyen303/big-data-cs5542/wiki/Lab-3-Spark-Machine-Learning,-Android-Object-Detection-with-Clarifai-and-Spark
   * Source @  https://github.com/waynenguyen303/big-data-cs5542/tree/master/Lab-3-source/spark-api-server

## 2. TensorFlow Server REST API & Web Client

![](https://github.com/waynenguyen303/big-data-cs5542/blob/master/Lab-6-documentation/Lab-6-screenshots/Screenshot%20(386).png)
* https://github.com/sugyan/tensorflow-mnist shows a simple restAPI example by using Flask and loading pre-trained mode (restore).

![](https://github.com/waynenguyen303/big-data-cs5542/blob/master/Lab-6-documentation/Lab-6-screenshots/Screenshot%20(387).png)
* Architecture and work flow of TensorFlow REST API and web client


## 3. Image Classification using Tensorflow Lite
* Tutorial to implement TensorFlow Lite @ http://androidkt.com/image-classify-tensorflow-lite/
 
![](https://github.com/waynenguyen303/big-data-cs5542/blob/master/Lab-6-documentation/Lab-6-screenshots/Screenshot%20(388).png)
* Architecture and work flow of TensorFlow Lite
* Source @ https://github.com/waynenguyen303/big-data-cs5542/tree/master/Lab-6-source/TensorflowLite-master