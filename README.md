# Object-Detection-using-OpenCV
-------------------------------

Detect objects such as aeroplane, person, dog, car, bicycle, and more using a pre-trained MobileNet SSD deep learning model.

Detectable Objects:
--------------------
The following objects can be detected:

aeroplane  
bicycle  
bird  
boat  
bottle  
bus  
car  
cat  
chair  
cow  
diningtable  
dog  
horse  
motorbike  
person  
pottedplant  
sheep  
sofa  
train  
tvmonitor

Project Structure
------------------

|-- object_detection.py  

|-- MobileNetSSD_deploy.caffemodel 

|-- MobileNetSSD_deploy.prototxt  

|-- README.md  

🛠 Requirements

Install required libraries:

pip install opencv-python numpy

 How It Works
--------------
Load pre-trained MobileNet SSD model (Caffe format)

Read frames from webcam or video

Pre-process input (blob, resize 300x300)

Run forward pass through the DNN

Filter detections based on confidence threshold

Draw bounding boxes & labels on detected objects

Usage
-------
1. Run object detection on webcam
2. 
python object_detection.py

3. Run on a video file
4. 
python object_detection.py --video input.mp4

5. Change confidence threshold
6. 
python object_detection.py --confidence 0.5

Conclusion
-----------
This project provides a simple but powerful approach to object detection using OpenCV.
You can integrate this into robotics, surveillance, analytics, and many real-time applications.


