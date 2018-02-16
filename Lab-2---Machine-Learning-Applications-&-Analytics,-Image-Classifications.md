# Video Machine Learning Applications & Analytics. Image Classifications with Naive Bayes, Random Forest, and Decision Trees
By Wayne Nguyen (ID:18) and Hongcheng Jiang (ID:6)

***
## 1. Video Machine Learning with Image Annotations and Analysis
* Use a simple application to give the summary of a video(choose three videos related to your project)by using Clarifai API. Using OpenImg Library to the key-frame images from the Clarifai API.
* Given the machine learning application, process three videos to get its main frames.  Apply the main frames to the image annotation application and summarize the results.
![](https://github.com/waynenguyen303/big-data-cs5542/blob/master/Lab-2-documentation/lab-2-screenshots/Screenshot%20(89).png)

### - A.  Clarifai API Key
![](https://github.com/waynenguyen303/big-data-cs5542/blob/master/Lab-2-documentation/lab-2-screenshots/Screenshot%20(90).png)
* The image annotation application will be using the Clarifai machine learning algorithm to annotate the main frames.  An API key needs to be created to use Clarifai's tools. https://www.clarifai.com/

### - B. Main (Key) Frames Application
![](https://github.com/waynenguyen303/big-data-cs5542/blob/master/Lab-2-documentation/lab-2-screenshots/Screenshot%20(92).png)
* Given the main frame application, pertain at least 3 videos of the .mkv format (an online video converter can be used if the video is in another format like .mp4 or .mov) and place it into an input folder. To process the video and make its main frames, simply type the video of choice into the path variable as highlighted in blue.  Execute the application and the resulting main frame images will be made in the output folder.  
* There are limitations to the size of the video that can be processed.  For this IDE, the memory heap gets overloaded if the video file is bigger than ~5 Mb and will crash the application.  

### - C. Image Annotation by Clarifai ML
![](https://github.com/waynenguyen303/big-data-cs5542/blob/master/Lab-2-documentation/lab-2-screenshots/Screenshot%20(93).png)
* Given the image annotation application, insert your Clarifai API key (appID and appSecret) highlighted in blue.  Then execute the application to a corresponding main frame image folder.  Once executed, the Clarifai machine learning algorithm will decide what the images are most likely to be and add annotations to the corresponding spots.

![](https://github.com/waynenguyen303/big-data-cs5542/blob/master/Lab-2-documentation/lab-2-screenshots/Screenshot%20(96).png) 
* With these annotations, the Clarifai machine learning algorithm also gives accuracy ratings to each annotation per image.  The results are printed out on to the console and also written as a text file for further data analysis.

### - D. Image Annotation Analysis in Python
 ![](https://github.com/waynenguyen303/big-data-cs5542/blob/master/Lab-2-documentation/lab-2-screenshots/Screenshot%20(97).png)
* With the annotations of the images saved as a text file, in python, I created a simple spark application to help analyze  the content of the video.  For each video, main frame images are made.  All of those images are then annotated and saved to one text file.  The code here will do a word count and rank the words in descending order.  The code also will rank the highest average accuracy of the annotations.  With these two ranking systems, we can see if the image annotations are truly correct with respect to the video or further work needs to be done with the machine learning algorithm.  Also with this we can possibly consider using this technique as an automated video describer if the algorithms consistently make the correct annotations.   

### - F. Video to Image Annotation Results
* All data analysis results can be seen here @ https://github.com/waynenguyen303/big-data-cs5542/tree/master/lab-2-source/python%20video%20analysis/vid-analysis-results

![](https://github.com/waynenguyen303/big-data-cs5542/blob/master/Lab-2-documentation/lab-2-screenshots/Screenshot%20(98).png)
![](https://github.com/waynenguyen303/big-data-cs5542/blob/master/Lab-2-documentation/lab-2-screenshots/Screenshot%20(101).png)
* Results of the clothing.mkv video.  This short video is about a woman in a store setting looking at some clothes on a rack. Since the camera never moved in this video, it only made one main frame image.  So this means that the word count summary really doesn't help us analyze this video since each word only happened once, but still available to see. The most accurate word at 97.7% was "indoors".  Next is "shelf" at 93.2%, then "house" at 92.8%.  So with these analytic results, we really didn't describe what was happening on the video.  It would help if there were more main frame images.  We can see that this is one of the downfalls of the main frame application and needs to be tinkered with.



![](https://github.com/waynenguyen303/big-data-cs5542/blob/master/Lab-2-documentation/lab-2-screenshots/Screenshot%20(100).png)
![](https://github.com/waynenguyen303/big-data-cs5542/blob/master/Lab-2-documentation/lab-2-screenshots/Screenshot%20(102).png)
* Results of the blackdress.mkv video.  This short video is about a woman walking in an industrial zone in a black dress and it is daylight outside.   Here we can see the main frame images that the application made is mostly dark.  This was when the video transition from a black screen to the woman walking.  Again this was probably the only time the camera "moved"  when it transitioned. The only main frames the application made was of the transition, making most of the images dark.  This kind of main frame acquisition needs to be further refined in this application to better pick up more important key frames. From the python data analysis, the most accurate word was "moon" at 98.6% but the video was in the daytime.  The most ranked words came out to be "no person", "art", "people", and "light" that happened at 17 times.  Again these annotations really didn't help us truly describe what the video was about.

![](https://github.com/waynenguyen303/big-data-cs5542/blob/master/Lab-2-documentation/lab-2-screenshots/Screenshot%20(103).png)
![](https://github.com/waynenguyen303/big-data-cs5542/blob/master/Lab-2-documentation/lab-2-screenshots/Screenshot%20(104).png)
* Results of the man.mkv video.  This video is about a man in a white space taking on and off his jacket.  Here we can see that the most accurate word is "abstract" at 99.3% that appeared twice. Then "art" at 98.5%, then "man" at 97.7%.  So here, the annotation finally made one correct description segment of the video.  Yet for the word count "people" came in first then "one" then "outdoors".  These descriptions are sort of all over the place and again not truly describing the video.

* All in all, we can see that the video to image annotation with these applications did not do a very good job at describing what is on the video.  Further work needs to be done to better capture main frames so that the annotations of the video images can help it better describe whats truly on it. Also the image annotations itself can be better refined to annotate the main subject versus just random segments of the image. 

**Source ** https://github.com/waynenguyen303/big-data-cs5542/tree/master/lab-2-source/clarifai-given/src/main/java, https://github.com/waynenguyen303/big-data-cs5542/tree/master/lab-2-source/python%20video%20analysis
***
 
## 2. Image Classifier Algorithms 

* Classify the images collected from a data set (for your project) using the below classification algorithms 
   * Naive Bayes, Random Forest, and Decision Trees
* Compare and Contrast accuracies

### -A. Data Collection
* For our project we are focusing on the fashion industry and their e-commerce through images.  A collection of shirts, shoes, hats, suits, watches, Adidas, dresses, pants, and coats images were taken from the internet with and without models.  These images were further broken down for training and testing purposes.  For some of the testing images, they were resize for uniformity and better prediction of the image.

### -B. Classification of Images by Naive Bayes, Random Forest, and Decision Trees algorithm
![](https://github.com/waynenguyen303/big-data-cs5542/blob/master/Lab-2-documentation/lab-2-screenshots/Screenshot%20(105).png)
* For all the images in the data set, they were ran thru an application given to us in class.  Necessary adjustments to the code was needed to run each classification algorithm separately.  Importation of the necessary libraries is also a must. See source folder for all the adjustment and necessary commenting out of code. https://github.com/waynenguyen303/big-data-cs5542/blob/master/lab-2-source/image_classification_Windows/src/main/scala/IPApp.scala

### -C. Results of Classification Algorithms on the Fashion Data Set
* Random Forest classification 
![](https://github.com/waynenguyen303/big-data-cs5542/blob/master/Lab-2-documentation/lab-2-screenshots/Screenshot%20(106).png)
   * Accuracy = 17.78%

* Decision Trees Classification
![](https://github.com/waynenguyen303/big-data-cs5542/blob/master/Lab-2-documentation/lab-2-screenshots/Screenshot%20(107).png)
   * Accuracy = 11.1%

* Naive Bayes Classification
![](https://github.com/waynenguyen303/big-data-cs5542/blob/master/ICP-5-documentation/ICE-5-screenshots/Screenshot%20(124).png)
   * Accuracy = 17.8%

* For images, these 3 classifiers did not do a very good job at predicting the test data set for our fashion features (hats, shirts, shoes, watches, etc.) We had a tie with the random forest and Naive Bayes classifiers at 17.78% and Decision trees at 11.1%.  All these prediction accuracy are very low. For text based data sets, these 3 algorithms can be very accurate, but for images we can see the limitations of these algorithms.  A deep learning algorithm coupled with these machine learning algorithms might help the accuracy go up to a satisfactory range.  Also since the image data set is relatively small, this really hurts the prediction accuracy versus a deep learning algorithm.  As for what classifier to use out of these three, we would choose the random forest algorithm since it gave the highest accuracy.  Random forest also gives better use of the bag of words method implemented here versus the Naive Bayes method.  The only downside is that it is computationally expensive versus Naive Bayes. 
* Since the accuracy of the Naive Bayes and random forest classifiers were the same.  We had to look at the confusion matrix to make sure that the data entry and coding was correct.  Since the confusion matrix were different, we concluded  that the implementation of the algorithms were correct and it just so happens that they both had the same accuracy.  

**SOURCE ** https://github.com/waynenguyen303/big-data-cs5542/tree/master/lab-2-source

  
