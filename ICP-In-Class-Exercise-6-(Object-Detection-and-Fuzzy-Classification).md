# ICE 6 - Object Detection and Fuzzy Classification
by Wayne Nguyen (ID:18) and Hongcheng Jiang (ID:6)


***
## 1. Key Frame Object Detection and Fuzzy Classification
* Use the video key frames from previous assignment for Image Classification/Object Detection Problem. 
* Handle fuzzy classification/object detection task using at least two classification algorithms (e.g., Decision Tree, Random Forest, Naïve Bayes). 
* Report the accuracy and confusion matrix obtained.


***
### A. Import Choice .mkv Video and Box Key Frame Image Feature
![](https://github.com/waynenguyen303/big-data-cs5542/blob/master/ICP-6-documentation/ICE-6-screenshots/Screenshot%20(142).png)
* Given the object detection application, import an .mkv video into the data folder and change the path name to the video as seen here high-lighted in blue.  
* The .mkv video needs to be relatively small, around 5Mb since the key frame application from Lab 2 will error out because of overloaded memory heap. https://github.com/waynenguyen303/big-data-cs5542/wiki/Lab-2---Machine-Learning-Applications-&-Analytics,-Image-Classifications 

![](https://github.com/waynenguyen303/big-data-cs5542/blob/master/ICP-6-documentation/ICE-6-screenshots/Screenshot%20(145).png)
* From the key frames application, key frame images are made from the video.  For this object detection application, we would want to box the feature we want to classify.  Here we have a boxed picture of the jacket we want to detect.  These images should be imported to the data folder as well.

![](https://github.com/waynenguyen303/big-data-cs5542/blob/master/ICP-6-documentation/ICE-6-screenshots/Screenshot%20(143).png) 
* The boxed images will be used as references in the object detection application.  The path name of the reference images needs to be added here as high-lighted in blue.  