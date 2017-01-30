As we have used OpenCV, going through OpenCV documentation will be helpful.

The sub tasks in this project are:
- [Face Detection][Face Detection using Haar Cascades]
- [Face Recognition][]

### Face Detection
For face detection part we are using Haar Cascades, for more information: [Face Detection using Haar Cascades][]. 
And this is handled at [*client-side*][Client-side codebase] part of the application.

### Face Recognition
For face recognition part we are using [Local Binary Patterns Histograms][]

Initially, we wanted this system to be a feature in [Bahmni][]. So,our expectation was to 
create face recognition system that
- Recognizes a person in front of the camera and returns associated identifier &mdash;
 if the system is previously trained with their images. So that we can open that particular 
 patient's records.
- informs that the person in front of the camera is new to the system &mdash;
 if the system is *not* trained with that person's images previously. So that we can create 
 a new account for that patient.

Out of these two we achieved first one &mdash; recognizing the person in front of the camera 
and returning the identifier associated. Our initial expectation was to get the 
*list of closest images* to the queried image and display them. But OpenCV's 
Face Recognizer's predict method is returning only one closest image.

We tried, but left the second one because of distance returned while comparing images in not 
satisfactory. [This question][Question] helps to better understand our problem.

We can also get distance([confidence][]) between the queried image and the returned closest match 
image. We can set the *threshold* distance to ignore those results with &mdash; greater 
distance than *threshold*.

We tried deciding on a *threshold* value in order to achieve the **second** goal. But in our 
observation the distance values of `True Positives` and `False Positives` is quiet close. So 
we are unable to decide on a *threshold*.

We used [Yale Face Database][] to observe the *distance* values.

Then we wanted to get the internal model data &mdash; histograms, to understand how the 
distance values are  generated and to see whether we can achieve our **second** goal by some 
other means.

For practical examples of complete flow:
- [Face Detection and Recognition (Theory and Practice)][] 
- [Face Recognition in Videos with OpenCV][] 

will be helpful.

---
Questions that can help:

- [Face Recognition using LBP confused with unknown Faces](http://answers.opencv.org/question/102520/help-face-recognition-using-lbp-confused-with-unknown-faces/)
- [Better results in face recognition](http://answers.opencv.org/question/74242/how-to-get-better-results-with-opencv-face-recognition/)
- [Java implementataion of face rec](http://answers.opencv.org/question/64655/java-implementation-of-face-recognition-using-opencv/)

[Local Binary Patterns Histograms]: http://docs.opencv.org/2.4/modules/contrib/doc/facerec/facerec_tutorial.html#local-binary-patterns-histograms
[Face Recognition]: http://docs.opencv.org/2.4/modules/contrib/doc/facerec/facerec_tutorial.html#face-recognition-with-opencv
[Face Detection using Haar Cascades]: http://docs.opencv.org/trunk/d7/d8b/tutorial_py_face_detection.html
[Face Detection and Recognition (Theory and Practice)]: http://eyalarubas.com/face-detection-and-recognition.html
[Face Recognition in Videos with OpenCV]: http://docs.opencv.org/3.0-beta/modules/face/doc/facerec/tutorial/facerec_video_recognition.html
[Yale Face Database]: http://vision.ucsd.edu/content/yale-face-database
[Bahmni]: http://www.bahmni.org/
[Question]: http://answers.opencv.org/question/102520/help-face-recognition-using-lbp-confused-with-unknown-faces/

[Client-side codebase]: https://github.com/Future-Focus-Tech/FaceRecognitionClient
[confidence]: http://answers.opencv.org/question/12036/confidence-value-and-threshold-in-opencv/