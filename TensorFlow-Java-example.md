This example project shows you how to use TensorFlow from Java programs using Gradle as build and dependency management tool. TensorFlow Java API is a new opportunity to use TensorFlow from Java applications. 
On the [official TensorFlow site](https://www.tensorflow.org/install/install_java) you can find a description about the Java API usage with Maven using an Inception model.  In my sample code I used the YOLO vesion 2 to detect and classify objects.

### How it works?

<table>
  <tr>
    <td><img src="https://github.com/szaza/tensorflow-java-yolo/blob/master/src/main/resources/image/cow-and-bird.jpg" title="tensorflow java example cow and bird" alt="tensorflow java example cow and bird" width="500"/></td>
    <td><img src="https://github.com/szaza/tensorflow-java-yolo/blob/master/sample/cow-and-bird.jpg" title="tensorflow java sample" alt="tensorflow java sample" width="500"/></td>
  </tr>
  <tr>
    <td>Input image</td>
    <td>Bird and cow detected by YOLO using TensorFlow Java API</td>
  </tr>
  <tr>
    <td><img src="https://github.com/szaza/tensorflow-java-yolo/blob/master/src/main/resources/image/eagle.jpg" title="tensorflow java yolo eagle" alt="tensorflow java yolo eagle" width="500"/></td>
    <td><img src="https://github.com/szaza/tensorflow-java-yolo/blob/master/sample/eagle.jpg" title="tensoflow java yolo sample" alt="java tensorflow yolo sample" width="500"/></td>
  </tr>
  <tr>
    <td>Input image</td>
    <td>Bird detected by YOLO using TensorFlow Java API</td>
  </tr>  
 </table>

### Compile and run

##### Clone the git repository
Clone the git repository form the following address: [TensorFlow Java example](https://github.com/szaza/tensorflow-java-yolo).

##### Download frozen graphs
Before compiling the application you have to create/download some graph definition files. To try out the application you
can use my frozen graphs, which are trained to the Pascal VOC data set with 20 classes. You can download them from my
google drive [here](https://drive.google.com/open?id=1GfS1Yle7Xari1tRUEi2EDYedFteAOaoN). Place these files under the
`src/main/resources/YOLO` directory.

Please make sure that you've set properly the *GRAPH_FILE* and *LABEL_FILE* variables in the [Configuration](https://github.com/szaza/tensorflow-java-yolo/blob/master/src/main/java/edu/ml/tensorflow/Config.java) file.

##### Compile the source by using Gradle
By default it runs on CPU. If you want to run this program with GPU support please add this line to the `build.gradle` file: <br/>
`compile group: 'org.tensorflow', name: 'libtensorflow_jni_gpu', version: '1.6.0'`

Specify the path for the image in the [Main](https://github.com/szaza/tensorflow-java-yolo/blob/master/src/main/java/edu/ml/tensorflow/Main.java) class (for sure it can be modified to read from the command line arguments).<br/>
Compile the code with the following command: `./gradlew clean build`

##### Run the application
Type the `./gradlew run` command in the command line window and hit enter. You are done!
The output is printed out with the LogBack logging framework so, it looks like:

`INFO  edu.ml.tensorflow.ObjectDetector - Object: cow - confidence: 0.8864294` <br/>
`INFO  edu.ml.tensorflow.ObjectDetector - Object: bird - confidence: 0.64604723`

##### FAQ
Is it much slower than the TensorFlow Python or TensorFlow C++ API? <br/>
   No, because it communicates through Java Native Interface (JNI)

<table>
  <tr>
    <td><img src="https://github.com/szaza/tensorflow-java-yolo/blob/master/src/main/resources/image/tesla.jpg" title="tensorflow java tesla" alt="tensorflow java tesla" height="400"/></td>
    <td><img src="https://github.com/szaza/tensorflow-java-yolo/blob/master/sample/tesla.jpg" title="java tensorflow tesla" alt="java tensorflow tesla" height="400"/></td>
  </tr>
  <tr>
    <td>Me and a tesla</td>
    <td>Unfortunately, it is not my car.</td>
  </tr>
</table>
Hopefully, one day...

##### Further projects
If you would like to create a client-server architecture with Spring Framework check this project: [TensorFlow Java tutorial with Spring](https://github.com/szaza/tensorflow-java-examples-spring).
In case if you would like to run real time object detection system on android devices, please check the following project: [Real time object detection on Android](https://github.com/szaza/android-yolo-v2).
