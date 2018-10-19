# The Bus Factor Installation Manual

## 1 - Introduction

---

The following document details an overview of the installation process for the 'Bus Factor' Software. 


### 1.1 - Overview

This manual will guide you through the installation process for "The Bus Factor" software system. 

There are some important things to note before the installation process.

### 1.2 - System Requirements

| Feature | Required |
| --- | ---|
| OS | Mac / Windows (64 Bit) |
| Hard Drive Space | Approx. 15GB |
| CPU | Good |
| Webcam | Any |

## 2 - Installation

The Bus Factor software requires several external software components to work.
* ManyCam
* C++ Build Tools (Windows)
* XCode (Mac)
* Python 3.6
* AI Weights 

---

### 2.1 - Installing ManyCam

The full functionality of this software (working in tandem with a twitch livestream) requires the ManyCam program, in order to allow multiple processes to access the camera at any given time. 

To install ManyCam: 
* Download the ManyCam software from the [ManyCam Website](https://download.manycam.com/)
* Follow the ManyCam installation instructions.

---

### 2.2 - C++ Build Tools

The C++ Build Tools are a core requirement of the machine learning library 'Darkflow', which is a core part of the Bus Factor system. This procedure is slightly different for Windows and Mac.

#### 2.2.1 - Windows Installation

To install the C++ Build Tools: 
* Download your system-appropriate C++ Build Tools installer from the [Visual Studio website](https://visualstudio.microsoft.com/downloads/#build-tools-for-visual-studio-2017)
(IMAGE)
* Run the installer, and install the selected software. Make sure to include the optional installs that are pre-selected.


#### 2.2.2 - Mac Installation

Mac devices make it easy to install the required C++ Build Tools.  
Simply go into terminal, and enter `xcode-select --install`

#### 2.2.3 - Linux Installation

At present, there is ***no known way*** of obtaining the C++ Build Tools on Linux.

---

### 2.3 - Python 3.6

Python 3.6.6 (64 Bit Distribution) is required for the Bus Factor system to function. 

You can get this from the [Python website](https://www.python.org/downloads/release/python-366/)

In terminal, enter `python --version` to ensure that Python 3.6.6 has installed correctly.  
If the version is not 3.6.6, you will have to manually configure your system's environment variables to use the correct version of Python.

---

### 2.4 - Package Requirements

The Bus Factor software includes an installation shell script which can be used to install all of the python packages required for the project.

* Navigate to the Bus Factor directory, and locate the `windows.sh` script. 
* Run the `windows.sh` script:
* This should install all of the requirements automatically. If this doesn't work, you can manually install the requirements. 
* Run command `pip install requirements-windows.txt` (if on Windows) or `pip install requirements-mac.txt` (if on a mac). 
* Download the Darkflow repository by using `git clone https://github.com/thtrieu/darkflow.git`
* `cd darkflow` into the darkflow directory
* `pip install .` to install darkflow.
* `cd -` to return to the top level of the project.
* Finally, call `rm -rf darkflow` to remove the darkflow repository from the project, as this is no longer required.

---

### 2.5 - GPU Option

The Bus Factor has an option to run the classification AI from the GPU. This is not a fully tested option, but the instructions for doing so are as follows:

#### Prerequisites:

* AMD Graphics Cards are not currently supported for GPU usage, as CUDA does not support AMD Graphics Cards.
* A CUDA-Compatible NVIDIA Graphics Card is required. Not sure if your graphics card is CUDA compatible? Find out [here](https://developer.nvidia.com/cuda-gpus)

#### Installation

* `pip install tensorflow-gpu` from terminal anywhere. The requirements for this are as follows
    * [NVIDIA GPU drivers](https://www.nvidia.com/drivers) —CUDA 9.0 requires 384.x or higher.
    * [CUDA Toolkit](https://developer.nvidia.com/cuda-zone) —TensorFlow supports CUDA 9.0 (**NOT HIGHER**).
    * [cuDNN SDK](https://developer.nvidia.com/cudnn) (>= 7.2)
     
### 2.6 - AI Weights

Download the trained [AI Weights](https://mega.nz/#!wYUSmYAb!3_9IozZ1QVvBsh9DtQ2PlUwWstw5ttlIvENpqubpOz8) extract them into src/ckpt folder within the cloned repo.


### 3 - Conclusion

The Bus Factor software should now be ready to use! Enjoy!

*Having a problem with installation? [Email us](mailto:gitlab-incoming+ENGR301-302-2018/Project-11/Bus-Factor@ecs.vuw.ac.nz)!*

