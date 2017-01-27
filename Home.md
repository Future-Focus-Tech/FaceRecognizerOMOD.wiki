Welcome to the FaceRecognizerOMOD wiki!


#Aim
This project's aim is to provide functionality of face recognition as an [OpenMRS][] module.
Identifying patients using face recognition to consistently using their medical records.
One of other aim is to digitize the patient information. It will be useful for projects related health.
For more information [Imagining Patient Experiences with Face Recognition, IoT and OCR][]

# Implementation

## Server-side
### About this repository
This repository is **server-side** part of the application. In this code base 
only *face-recognition* is handled. Client-side part of the application 
should do the *face-detection* part of it and send those detected faces to 
*server-side*.

For now we have implemented two methods on server-side.
- Train for face.
- Recognize a face.

#### Technologies
- [JavaCPP][]

We are using OpenCV functionality in Java using JavaCPP.

The artifact will be a `.omd` file. You will need OpenMRS to load and execute it.



## [Client-side][Client-side codebase]

[JavaCPP]: https://github.com/bytedeco/javacpp
[OpenMRS]: http://openmrs.org/
[Imagining Patient Experiences with Face Recognition, IoT and OCR]: https://www.thoughtworks.com/insights/blog/imagining-better-patient-experience-face-recognition-iot-and-ocr
[Client-side codebase]: https://github.com/Future-Focus-Tech/FaceRecognitionClient