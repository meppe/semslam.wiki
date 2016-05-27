
This repo builds on the following projects:

* opencv (Computer Vision Toolset, version 2.4.8)
* Robot Operating System (version indigo)
* image_pipeline (ROS package)
* lsd_slam (ROS package)
* caffe (Deep Learning Toolset)
* py-faster-rcnn (Object detection framework)

These will all be accessed within ROS via a wrapper package. For building these things, it is crucial to use different python libraries. 

* opencv: Ubuntu built-in Python 2.7.6
* lsd_slam: Ubuntu built-in Python 2.7.6
* caffe: Anaconda Python 2.7.6
* py-faster-rcnn

## Install opencv 2.4.8
Follow the instructions here:

http://docs.opencv.org/2.4/doc/tutorials/introduction/linux_install/linux_install.html#linux-installation

After doing make and sudo make install, I also did the following additional steps which are described on http://www.samontab.com/web/2014/06/installing-opencv-2-4-9-in-ubuntu-14-04-lts/. However, I don't know if this was really necessary:

    sudo gedit /etc/ld.so.conf.d/opencv.conf

add the following line to the (possibly empty) file that opens:

    /usr/local/lib

The run 
    sudo ldconfig

Add the following line to your .bashrc
export PKG_CONFIG_PATH=$PKG_CONFIG_PATH:/usr/local/lib/pkgconfig

Reboot computer

## Install ROS Indigo

Follow the instructions here:
http://wiki.ros.org/indigo/Installation/Ubuntu

We assume that you have created a catkin package path and call it $ROS_PATH in these instructions.




## Install lsd_slam

This needs to be installed with the Ubuntu Python 2.7.6. Clone and follow the instructions from here:

https://github.com/tum-vision/lsd_slam

Clone in your $ROS_PATH/src folder. Important: to build use rosmake, not catkin_make. 

## Install image_pipeline

This is required for camera calibration. Clone from here https://github.com/ros-perception/image_pipeline 
(make sure you checked out the indigo branch)

after cloning into your $ROS_PATH/src directory, do a catkin_make. If that fails with an error saying that OpenCV_DIR is not set properly, remove all subdirectories in $ROS_PATH/src/image_pipeline _except camera_calibration_. Then try catkin_make again. 

## Install caffe (Built-in Python 2.7.6 that comes with Ubuntu 14.04)

Follow the instructions here: http://caffe.berkeleyvision.org/installation.html#compilation

### Compiling with Anaconda Python
The caffe version will probably not work when using the normal 2.7.6 Ubuntu that comes with Ubuntu. Hence, I used the anaconda version. To enable Anaconda, unceomment the folowing lines in caffe's Makefile.config:

    ANACONDA_HOME := $(HOME)/anaconda2
    PYTHON_INCLUDE := $(ANACONDA_HOME)/include $(ANACONDA_HOME)/include/python2.7 $(ANACONDA_HOME)/lib/python2.7/site-packages/numpy/core/include
    PYTHON_LIB := $(ANACONDA_HOME)/lib

make sure these variables are not overwritten later in the Makefile.config by the Ubuntu-Python variables. 

To run anaconda, it is also necessary to add it to the LD_LIBRARY_PATH:

    export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/home/meppe/anaconda2/lib

The following exports are probably also required:

    export PATH="/home/meppe/anaconda2/bin:$PATH"
    export LD_LIBRARY_PATH="/lib/x86_64-linux-gnu:$LD_LIBRARY_PATH"

For compiling caffe I used the make, not the cmake option described in the instructions. 

    make all -j4 (where 4 is the numbers of cores you CPU has)
    make pycaffe

If errors occur, the following may or may not help:

    export PKG_CONFIG_PATH=$PKG_CONFIG_PATH:/usr/local/lib/pkgconfig
    export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/usr/local/lib

### Compiling with Python 2.7.6
The problem with using Python 2.7.6 is that when running py-faster-rcnn, the following error occurs:
    ImportError: libhdf5_hl.so.10: cannot open shared object file: No such file or directory

This can be fixed in two ways: 
* creating a symlink from /usr/lib/x86_64-linux-gnu/slibhdf5_hl.so.7 to /usr/lib/x86_64-linux-gnu/slibhdf5_hl.so.10, 
* installing anaconda python and adding <anaconda_dir>/lib to $LD_LIBRARY_PATH (the folder contains the .so files). However, in both cases, the following error occurs:
    
    KeyError: "Couldn't find field google.protobuf.GeneratedCodeInfo.Annotation.path"

So far, I have not found a way to fix this



## Install caffe (Anaconda Python 2.7)
I first thought it is important to have the anaconda python version installed, and to have the paths set as follows:

    export ANACONDA_PATH=<path/to/anaconda>
    export PATH="$ANACONDA_PATH/bin:$PATH"
    export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:$ANACONDA_PATH/lib
    export LD_LIBRARY_PATH="/lib/x86_64-linux-gnu:$LD_LIBRARY_PATH"

However, turned out this is not true

## py-faster-rcnn

Clone it from here: https://github.com/rbgirshick/py-faster-rcnn.git
    

