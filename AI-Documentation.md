# ENGR 302 "The Bus Factor" AI Manual

## 1 - Introduction
This manual provides an overview of the  AI system that the Bus Factor uses, how to train the AI, and the quirks of the AI that users should be aware of.

---

## 2 - Overview of the AI

The Bus Factor uses a form of AI called Real Time Object Detection.  
Put simply, it produces bounding boxes around objects that it identifies within a provided 2D image. These object predictions can be limited to only certain types of objects, and made more accurate via training in this context, the AI system. What makes this detection “*real time*” is that the time it takes to classify objects in one image is fast enough for a feed of classified images to be displayed as a video, thus allowing for videos or webcams to be used as an input source. 

This Real Time Object Detection AI comes from a Python package called DarkFlow -  a wrapper around another AI package called TensorFlow.  
DarkFlow uses a Machine Learning technique known as **YOLO**, also known as “***You Only Look Once***" from the TensorFlow package.

The Bus Factor system implements DarkFlow in the ai.py file, in the 'model' directory.  
The AI has been built to run on its own thread, for better performance in a classification loop.

The frequency of the classification is defined by the classification rate, which can be passed in to the program as an argument when it is launched. The program arguments are as follows:

``python main.py <Classification Rate> <Run-Type> <Load>``

An external source (webcam or video file) will feed the AI frames to classify, and move along the counter on when the AI has completed classification on an image. After the AI has completed a classification, a list of classification object details will be produced. This object details is made up of the object **Label**, the prediction **Confidence**, the Top Left and the Bottom Right **Points** of the bounding box. This list of classification details will be returned to any classification observers that are currently observing the AI. 

---


## 3 - Training the AI System
The process of training the AI is rather technical, and those who are not familiar with AI systems may find this challenging.

### Prerequisites:
* CPU or GPU installation of Bus Factor
* Large set of images to train on.

First, we need to annotate these images for bus objects. 
This annotation must follow the XML Pascal VOC format. The annotation will tell the training script where the bounding boxes are for the objects, and what type of object it was.

The you may want to download the existing [training data](https://mega.nz/#!IYFUmarB!a0WUXLIb9EbdaSixwnA0GRtvOSb8NnMQR5njsFxKa7I) as you train as well  

#### Annotation Process:  

1. Create the following folder structure one directory above the Bus-Factor installation 

```
├── resources
│   ├── toClass
│   ├── annotations
│   └── imgData
```
2. Put all the images you want to train on into the toClass folder (*i.e Images to be Classed*).
3. Put all of the previous trained data into both 'annotations' and 'imgData'.
4. Run the command `python src/scripts/annotate.py bus` in the Bus-Factor directory.  
(*bus is the parameter for what type of object is being annotated in the image*) 
5. A matpotlib window should have appeared with your first image to annotate. 
    * (*If this has not happened, there is something wrong with the console you are using, or with the Bus-Factor installation*).
6. Draw bounding boxes around all Buses in the image (*individually*) with a left click and drag. An annotation will be generated as soon as you release the mouse click.  
    * (Note: There is no opportunity to edit annotations after they are placed, so be cautious).
    * (Note: you can press **W** on keyboard to go to next image and delete current image useful when your one image with no buses or poor image)
7. Press **Q** on the keyboard to go to the next image to annotate. Keep doing this until you run out if images to annotate, or you get bored.
8. Now that you finished annotating you'll find the annotations xml files in annotations folder and images you annotated in imgData, both which are need for training.

Now with the annotation complete, we're ready to train the AI system. This can be done via GPU or CPU. 
* (***Note**: that gpu will be a lot faster, though make sure to use option that the Bus Factor has been installed to support*). 


#### Training Process:
In the Bus Factor directory run one of the following commands:

##### CPU training
```
flow --model src/model/cfg/tiny-yolo-voc.cfg --load bin/tiny-yolo-voc.weights --train --annotation ../resources/annotations --dataset ../resources/imgData
```

##### GPU training (Requires GPU Installation completed)
```
flow --model src/model/cfg/tiny-yolo-voc.cfg --load bin/tiny-yolo-voc.weights --train --annotation ../resources/annotations --dataset ../resources/imgData --gpu 0.8
```

There should now be a console output, producing information about steps and losses. 
Once the moving average loss gets close to 1 and rests, the training process should be stopped, to prevent over-training of the AI system.  
All this should produce a set of checkpoint weight files in the folder called `ckpt`, pick the checkpoint weight files that you want to use, (normally the highest number (4 files per checkpoint weight)) and move them into `src/ckpt`

And you have now successfully trained the AI and from now on you'll need to specify weights number as parameter when you run Bus Factor. You can also run acc_classification test under tests in src to see if you improved the accuracy.

---

## 4 - Switching Training Sets

As said in training section you'll need to specify weights number as parameter, this done by 3rd parameter when running the program like so.

``python main.py 4 cpu 1625``

With the 1625 being the number of the weights you want to use in ``src/ckpt`` the other parameters are explain in user documentation if don't know what the others do.


---

## 5 - Quirks of the AI System

* Because the AI is bound to the classification rate when performing classifications on a frame, there can be visible Lag Spikes in the program when this occurs.
* When training, it is important to annotate buses even when they are clipping out of the image or are otherwise obscured. If this is not done, the AI won't learn to classify objects as buses unless they are wholly visible and unobscured in the frame, which will hurt the accuracy of the system.
* When the classification of a frame is completed and the classifications are returned to the observers, there is no particular ordering of classifications. This means that you can't keep track of buses based on their position in the classification array.
* The AI can classify a bus more than once, if this starts to happen too much you may need to tune the threshold value in ai.py.
* Running in GPU will provide a significant performance boost for both training and running, even if the GPU is a slightly old but supported by CUDA it should still be better than most CPUs.

---

## 6 - Extra Resources

* [DarkFlow Repo](https://github.com/thtrieu/darkflow) has some of it's own documentation about working the darkflow ai.
* [YouTube Video](https://www.youtube.com/watch?v=eFJOGsQ_YTA) of training the the darkflow ai.