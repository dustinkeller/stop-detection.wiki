# Preliminary Research/Theory
The initial ideas that were considered when architecting this solution involved Automatic Number Plate Recognition (ANPR) and Contour Approximation (Rectangle Localization)

## ANPR
At its simplest, ANPR can be broken down into the following steps:

* Plate localization
* Plate orientation and sizing
* Normalization
* Character segmentation
* Optical character recognition (OCR)
* Syntactical/geometric analysis
* Averaging of values over multiple images

## Contour Approximation (Rectangle Localization)
To identify license plates in the first place, an option was using OpenCV's `approxPolyDP` function which would allow the detection of rectangles. Since license plates are (approximately) rectangular in nature, detecting rectangles would allow the plates to be localized. OpenCV uses the Ramer-Douglas-Peucker algorithm, which can take a curved and approximate it with simple straight lines to a certain precision specified by a parameter ε (see demonstration below).

![image](https://lh4.googleusercontent.com/NJjqzOoXcJ9D_wa-6di-JDYms4CwhDVRaI3MURqcfjUQXiqII_TMQYHhqYGMJyvv-4JfCdrzmrnOjnqO_Swe2xDMx1PI3lMYi6oUw0L4mmtxoN28w-Rgpb1fI0rjMxKA1iYZaDFC=s0) 

# Object Detection with AutoML (unused)
AutoML, available on Google Cloud's Vertex AI platform, allowed an EDGE model to be exported and used on devices such as the Raspberry Pi 4B. The precision looked promising, however since there is no documentation available regarding the network architecture/theory behind AutoML's models, this approach was scrapped. The following dataset on Kaggle was used: [US license plates- Image Classification](https://www.kaggle.com/datasets/gpiosenka/us-license-plates-image-classification/suggestions?status=pending&yourSuggestions=true).

# Object Detection with YOLOv8
The same dataset was then used to train a YOLOv8 model. The dataset had to be preprocessed in order to be converted into an appropriate format for YOLOv8. Find the preprocessing script here: 
* [dustinkeller/license-data-preprocessing](https://github.com/dustinkeller/license-data-preprocessing/tree/main)

Unfortunately, the dataset was unsuitable for object detection. Since the plates took up the entirety of each image, this meant that, during inference, the plates also had to be taking up a majority of the screen. This would not be the case if a car was to approach the camera mounted onto the stop sign.

Therefore, a new dataset was chosen from Kaggle: [Car License Plate Detection](https://www.kaggle.com/datasets/andrewmvd/car-plate-detection?rvi=1) on Kaggle. Bounding boxes were created by the team using an online utility known as Roboflow, and then images were exported into an appropriate format for YOLOv8 training. Find the training Jupyter notebook, alongside relevant statistics, here: [dustinkeller/yolov8-plate-detection](https://github.com/dustinkeller/yolov8-plate-detection).


