# The Bus Factor Technical Documentation

## 1 - Introduction

The following is technical documentation for The Bus Factor project. The contents cover many of the technical elements that one may wish to modify based on their setup, and future applications of the software. This document is accurate as of 18/10/2018 - due to the open source nature of the application this may become outdated. The target audience for this technical documentation is for the average open source contributes and people that want to continue and expand the project. 

### 1.1 - Overview

This document provides an overview of the Bus Factor system. To begin with there is an explanation of each component of the system, regarding the usage and part that component plays in the overall architecture. What follows is a general rundown of various technical topics the user might want to know and modify.

### 1.2 - Contents

* 2 - Component Architecture
* 3 - Script Descriptions
* 4 - General Technical User Documentation

---

## 2 - Component Architecture

The Architecture Document contains a graphical overview of the architecture of the system, which is well paired with the following explanations.

### 2.1 - ckpt

This package pertains to the AI system of The Bus Factor, it contains the weights and index files which are provided to the YOLO model for it to accurately detect buses. The weights are specifically trained for our situation. All four files are required for the program to work, but are not human readable and are generated through the training process for the AI. They tie into the model in the AI class, where they are read in upon program start.

### 2.2 - controller

The Controller component governs the Observer interaction for the system, acting as the C in MVC. It ties together the model, AI and GUI by establishing Observers which are references to the other components, to pass frames, classifications and tool shapes, between the components. Thi component contains 2 classes: controller and observer. The observer class is an interface implemented by the 3 types stated prior. It has a single method, update, which is called whenever the controller prompts a new update. The controller class has the 3 implementations of the interface and handles these updates.

### 2.3 - external

The External package involves the majority of the camera integration and manipulation: establishing the camera/video object to be used by other aspects of the system ```cam.py```, clipping of the frame based on a tuple of points ```clip.py``` and the generation of videos upon the trigger of the event ```stored_frames.py```. Cam reads in either the camera or a path to a video, in which our model performs the classifications on, and is displayed by the UI. Clip simply takes the coordinates provide and outputs a cropped frame. Stored frames collects frames before and after the trigger, then compresses them into a short video in the directory.

### 2.4 - model

The Model package is the primary business logic of the application. It comprises the core logic of our application, the steps required to detect a bus and a light, to dictate when an event has occurred. The AI aspect of this is explained in the separate AI documentation, however this is a key aspect of the model, and is implemented within ```ai.py```.  

```bus.py``` and ```bus_tracker.py``` work in tandem: bus is the Object and bus_counter tracks bus objects from the classifications, to single out each detection so as to not count each detection as a new intersection. ```bus_counter.py``` writes out the violations to a text file 
for OBS usage. 

```config.py``` is the system that loads in the previous config for the system, if the setup is undisturbed. There is then ```model.py``` which ties all the detection aspects together, the logic to govern a successful detection of a bus. Another aspect of the detection,```traffic_light.py```, is establishing when a traffic light is red. This class handles the correct placement of the box for the traffic light alongside outputting if a light is red based on a colour mask. 

### 2.5 - scripts

The Scripts package is not directly part of the architecture; it is used for training the AI, with 2 classes for annotating images and generating the XML documents.

### 2.6 - test

Housing our test suite for the project, this package contains the structure to test our classification accuracy. By having a JSON file and a series of images, you can test the amount of human identified buses in an image compared to how many the AI discerns.

### 2.7 - ui

The UI package contains all aspects of the UI that the user sees and interacts with other than the actual video feed. From the tools, buttons and alerts on screen ```debug_ui.py```. This class establishes and builds the UI, whilst allowing for user input to generate the traffic light and intersection line tools. All user input is handled here.

### 2.8 - util

The Util package works in tandem with the AI as it houses the classification object. This object is generated when the AI creates a classification, to have a human workable component by returning the confidence and points of a box in which the AI believes a bus is inside.

--- 

## 3 - Script Descriptions


| Script       | Usage         | 
| :-------------: |:-------------:| 
| train.sh      | AI training  |
| windows.sh | Windows installation      | 
| mac.sh     | OSX installation |
| annotate.sh     | Annotate images for AI  training    |
| url-text.py | Modified OBS script to update more often      | 


--- 

## 4 - General Technical User Documentation

### 4.1 Webcam

In main.py, passing in no argument to cam (line 22) results in it passing in 0 thereby defaulting to the first webcam. Changing this to a prerecorded video can be achieved by passing in the path. e.g. 'cam = Cam(path)' 


### 4.2 Classification

The buses are tracked using YOLOv2 which is a real time object detection algorithm. Our model utilizes a version of this algorithm that has been implemented in [TensorFlow](https://github.com/thtrieu/darkflow).  
This object detection algorithm has been specifically trained on Wellington Buses, and has been configured to only recognize and detect buses.

Object (bus) Classification occurs every 4 frames by default by the algorithm. This default is set in the constructor 'classification_rate=4' (line 13, ai.py). To specify the classification rate, you can pass the classification rate as the first command line arguments when running the program (python main.py update_rate path).

Upon classification, the buses are tracked to ensure that a newly classified bus isn't an existing bus. This is done by comparing distances between currently classified buses and existing recordings of bus positions in model/bus_tracker.py.

The bus position is tracked every 'self.fps/6' (line 57, model.py). In other words, 4 times a second (24FPS), instead of every frame, as before. This can be changed to be less frequent if need be.


You can change the options of the AI in ai.py. The options variable (line 15), shows the path to the model settings file(cfg file), version of weights that are being loaded, and threshold of detection. 

The ckpt folder contains the weights (e.g. ckpt/tiny-yolo-voc...)


### 4.3 Screen Settings

In main.py, the framerate (fps) and resolution (res) can be modified from the current default of 24 fps and 1280 by 720 resolution.

### 4.4 Detection Algorithm

The detection rate can be defined when the program is started. If not specified, this defaults to once every 4 frames. The information flow is as follows. 

1. The AI performs detection on the frame, generating classifications
2. Frame is updated alongside the tools
3. If the traffic light box exists, check for a red light
4. If there is a red light, check intersections