# The Bus Factor Technical Documentation

## 1. Introduction

---

The following is User Documentation for The Bus Factor project. The contents pertains to the many features of the application,
and how the user will interact with those features. This document is accurate as of 18/10/2018, due to the open source nature of the application,
this may become outdated and require revision.

---

### 1.1 - General Usage

Below is a description of intended behaviour and interaction with the application, for a general idea of how the application should optimally perform.

* Upon booting the application, the user has a camera point at an intersection with a traffic light, and buses in view.
* The user selects on the screen a point, using the default tool, the Line Tool, to select a line in which the buses will cross.
* The user selects the Traffic Light tool, and highlights a region around the red light section of a traffic light.
* The user then waits for a bus to run a red light, and the system will detect the light is red, and a bus has crossed the line, triggering a violation.

---

### 1.2 - Violation Detection

When a bus has been detected intersecting with the line, and they are running a red light a few things will happen. The first is in the background a clip of the event should generate, around 6 seconds, 3 seconds before and after the violation occured. The second is the bus_counter.txt will update, which the component OBS can point at will generate a change.

---

### 1.3 - Running the application

#### Client Computer

Accessing the command line application on the particular OS, enter

```
cd directory-to/bus-factor/src
```

Then you just need to run

```
python main.py
```



#### Parameters
Note that can run Bus Factor with parameters

```
python main.py <classification_rate> <mode> <weights> <source>
```
* Classification rate being amount of frame pass before the ai tries to class
* Mode being picking between ``cpu`` or ``gpu``, should base this on your setup and if you need the better gpu performance
* Weights being the number of weights files for the ai to load in ``src/ckpt``
* Source being the input that Bus Factor takes, this could be file path to video or number value in web cam

Example of running the Bus Factor on webcam without manyCam or OBS

```
python main.py 8 cpu 1625 0
```

Example of running the Bus Factor with manyCam and OBS while in gpu mode

```
python main.py 4 gpu 1625 1
```

Example of running the Bus Factor on a video input

```
python main.py 8 cpu 1625 C:\Users\User\Videos\vid.avi
```


#### General Usage

To run from command line, activate virtual environment in bus factor directory

```
source venv/Scripts/Activate
```

cd into src/

```
cd src/
```

Call main.py, referencing python executable in /venv/scripts, for example

```
~/Bus-Factor/venv/Scripts/python main.py
```

### 1.4 - Contents

1. Line Tool
2. Traffic Light Tool
3. Switching Tools 
4. Outputting to file
5. Manycam Integration
6. OBS Integration
7. Webcam
8. Configuration

---

## 2. Features

---

### 2.1. Line Tool

The Line Tool allows the user to specify a line through the intersection. This line should be positioned whereby buses that pass through are travelling through the intersection. The user can specify this line by clicking once on the screen, whereby the initial point will be placed down, and dragging to the end position of the line. Upon releasing the mouse click the end point will be specified, completing the line. 

The Line Tool is selected if there is a 'I' written in the UI box on the bottom left corner of the screen.

Note that currently a bus that has stopped at the red light can intersect with the line, which may result in false positives, given line is through the center of intersection area.


### 2.2. Traffic Light Tool

The Traffic Light Tool is a rectangular bounding box that checks whether the pixels within the red colour range or not.
The user can specify this bounding box by clicking once on the screen, whereby the initial point will be placed down, and dragging to the end position of the rectangle. Upon releasing the mouse click the end point will be specified, completing the line. 

The Traffic Light Tool is selected if there is a 'TL' written in the UI box on the bottom left corner of the screen.

When placing down the Traffic Light Tool, ensure that your placement is not overlapping on the edge of the visible traffic light, as the traffic light may be built within a white frame, and if white pixels are detected the system may misinterpret the white for the red light being on. 

### 2.3. Switching Tools

To change to the Traffic Light Tool from the Line Tool (or vice versa), the box located on the bottom left corner of the screen can be pressed, or the user can right click anywhere on the screen. The status of the tool is also displayed by the corresponding characters in the box.

### 2.4. Outputting to file

After an event has occured, allow the program around 10 seconds before closing to allow time for the clip of the event to be generated. The clip will be titled with the date of the occurance, and will be located in the src directory of the program.


### 2.5. Manycam Integration

To run the Bus Factor software alongside other systems that require access to the camera, ManyCam can be used to split the camera feed, making multiple 'virtual cameras' accessible to multiple programs.  
To do this, ManyCam should be started first. Then, the other camera-accessing software. Finally, the Bus Factor software should be started. This system looks for the first available camera, so it will not clash with the virtual cameras which have already been captured.


### 2.6. OBS Integration

OBS Studio (v21.1.0) has integration to allow a user to run custom scripts, such as Python or Lua files. The user can specify a Text (GDI+) source to link the script output to, resulting in it showing up in the window. A user can specify which exact Text (GDI+) source the script outputs to, in case there exists multiple sources. This can be seen in the image below where a drop-down menu is created for source selection.

There has been an updated python script, named url-text.py, which has been uploaded to the top layer of the project directory. This has been modified to update more frequently to read the traffic violation counter file every second. This should be replace the default script that was created on installation of OBS. Place the file in the directory {obs_install_directory}/data/obs-plugins/frontend-tools/scripts and replace the existing url-text.py file.

### 2.7. Configuration

In the bottom right corner of the screen, there is an option to save the current config. You click the box with the characters 'CF', to save. Upon reloading the application this will be loaded automatically. This should enhance the user experience by being able to recreate the setup each time.

---