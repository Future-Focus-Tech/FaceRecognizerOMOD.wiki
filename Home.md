Welcome to the FaceRecognizerOMOD wiki!


#Aim
This project's aim is to provide functionality of face recognition as an [OpenMRS][] module.
Identifying patients using face recognition, to consistently use their medical records,
in [Bahmni][], as a part of digitizing patient information. It will be useful for projects related to health.
For more information about our proof-of-concept, check [Imagining Patient Experiences with Face Recognition, IoT and OCR][].

# Implementation

## Server-side
### About this repository
This repository is **server-side** part of the application. Here, at server-side 
only *face-recognition* is handled. Client-side part of the application 
should do the *face-detection* part of it, and send those detected faces to 
*server-side*.

For now we have implemented two methods on server-side.
- Train for face &mdash; Should receive a set of faces, each assigned with a integer-identifier, to be trained.
- Recognize a face &mdash; Upon receiving a face, it will recognize the face and return identifier assigned to that person.

#### Technologies
- [JavaCPP][]

We are using [OpenCV][] functionality in Java using JavaCPP.

The artifact will be a `.omd` file. You will need [OpenMRS][] to load and execute it.



## [Client-side][Client-side codebase]

[JavaCPP]: https://github.com/bytedeco/javacpp
[OpenMRS]: http://openmrs.org/
[Bahmni]: http://www.bahmni.org/
[OpenCV]: http://opencv.org/
[Imagining Patient Experiences with Face Recognition, IoT and OCR]: https://www.thoughtworks.com/insights/blog/imagining-better-patient-experience-face-recognition-iot-and-ocr
[Client-side codebase]: https://github.com/Future-Focus-Tech/FaceRecognitionClient