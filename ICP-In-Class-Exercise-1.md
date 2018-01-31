# CS5542 Big Data Apps and Analytics - ICE 1
by Wayne Nguyen (hhn26e@mail.umkc.edu, student ID: 18) and Hongcheng Jiang (hjy74@mail.umkc.edu, student ID: 6)


## 1. Installation and Configuration of Software for CS5542
### A. Github Desktop and Git Shell
![](https://github.com/waynenguyen303/big-data-cs5542/blob/master/ICP-1-Documentation/ICE-1-ScreenShots/Screenshot%20(1).png)
* UI of Github desktop



![](https://github.com/waynenguyen303/big-data-cs5542/blob/master/ICP-1-Documentation/ICE-1-ScreenShots/Screenshot%20(9).png)
* git version is 2.15.1.windows.2 using the cmd
 




### B. ZenHub Plugin
![](https://github.com/waynenguyen303/big-data-cs5542/blob/master/ICP-1-Documentation/ICE-1-ScreenShots/Screenshot%20(2).png)
* Zenhub plugin is installed through the browser.  Once installed, the user can add issues, use the board, and get reports on the Github website.  The Zenhub icon can be seen here by the address bar.
 

### C. IDE Installation
- **IntelliJ**
![](https://github.com/waynenguyen303/big-data-cs5542/blob/master/ICP-1-Documentation/ICE-1-ScreenShots/Screenshot%20(11).png)
       - UI of IntelliJ.  IntelliJ IDE should also have SBT, Maven, and SCALA plugins installed. (spark optional)
 
- **PyCharm**
![](https://github.com/waynenguyen303/big-data-cs5542/blob/master/ICP-1-Documentation/ICE-1-ScreenShots/Screenshot%20(10).png)
       - UI of Pycharm.  Pycharm IDE should have tensorflow and spark plugins installed.
 
- **Android Studio**
![](https://github.com/waynenguyen303/big-data-cs5542/blob/master/ICP-1-Documentation/ICE-1-ScreenShots/Screenshot%20(4).png)
       -UI of Android Studio.  Android Studio IDE needs a current JDK and SDK (can be auto installed). An AVD emulator is recommended to run android applications on the desktop.
  

### D. SBT, Maven, Python 3.x Installation
![](https://github.com/waynenguyen303/big-data-cs5542/blob/master/ICP-1-Documentation/ICE-1-ScreenShots/Screenshot%20(6).png)
* Installation of SBT, Maven, and Python 3.x can differ per OS. (Follow instructions by OS)
* Installed SBT version is 1.1.0
* Installed Apache Maven version is 3.5.2
* Installed Python version is 3.5.4
 


### E. Spark Installation
![](https://github.com/waynenguyen303/big-data-cs5542/blob/master/ICP-1-Documentation/ICE-1-ScreenShots/Screenshot%20(7).png)
* UI of Spark in cmd.  Spark installation needs the JAVA_HOME, HADOOP_HOME, SPARK_HOME, and its path be set in the system's environments.  The winutils.exe should be set in the bin folder of the Hadoop program (or make a dummy hadoop folder).
 

### F. Tensorflow Installation (Check with script)
![](https://github.com/waynenguyen303/big-data-cs5542/blob/master/ICP-1-Documentation/ICE-1-ScreenShots/Screenshot%20(8).png)
* Tensorflow can be installed by using cmd or through an IDE.  
* The script: 
 
       - >>> import tensorflow as tf
 
       - >>> hello = tf.constant('Hello, TensorFlow!')
 
       - >>> sess = tf.Session()
 
       - >>> print(sess.run(hello))
 
* was ran in the python 3.5.4 interactive shell in cmd to check that tensorflow is correctly installed.
* The output: b'Hello, TensorFlow!' in the above picture shows that tensorflow ran and was correctly installed.
