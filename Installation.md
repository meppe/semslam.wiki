
This repo builds on the following projects:

* opencv (Computer Vision Toolset, version 2.4.8)
* NVIDIA driver, CUDA toolkit (v 7.5) and CUDnn (v. 5)
* Robot Operating System (version indigo)
* image_pipeline (ROS package)
* lsd_slam (ROS package)
* caffe (Deep Learning Toolset)
* py-faster-rcnn (Object detection framework)

These will all be accessed within ROS via a wrapper package. For building these things, it is crucial to use different python libraries. 

* opencv: Ubuntu built-in Python 2.7.6
* lsd_slam: Ubuntu built-in Python 2.7.6
* caffe: Anaconda Python 2.7.11
* py-faster-rcnn: Anaconda Python 2.7.11

## Clone git repository
First, clone this repository using 
   
    git clone https://github.com/meppe/semslam.git
    git submodule update --init --recursive

## Install NVIDIA Driver, CUDA and CUDnn

This is tricky, especially if you have a laptop with a built-in intel graphics card and an additional NVIDIA graphics card for performance. I hacked around for quite long; now I have the nvidia-352 driver running, but can not reproduce how I got there. Below are some guidelines:

### Proprietary NVIDIA drivers
You need the proprietary NVIDIA driver for Ubuntu. If you have problems, e.g., because you have a laptop with a built-in powersaving Intel graphics card plus a dedicated nvidia graphics card, follow these instructions:
http://rajat-osgyan.blogspot.de/2015/05/how-to-install-latest-nvidia-driver-in.html
I first installed the nvidia-361 driver on my ASUS Zenbook UX303LN, but this caused problems with CUDA. I then removed the 361 driver, and also the ppa sources and went back to the 352 driver, which then suddenly worked. 

To check your driver version enter 

    primusrun glxinfo | grep OpenGL

### CUDA
Download CUDA 7.5 from here:
https://developer.nvidia.com/cuda-downloads

Its best to download the .run file, in particular when you do not use the driver version that comes with the .deb (which is the nvidia-352 driver for cuda 7.5). Here's the direct link: http://developer.download.nvidia.com/compute/cuda/7.5/Prod/local_installers/cuda_7.5.18_linux.run

Here are detailed installation instructions: http://docs.nvidia.com/cuda/cuda-getting-started-guide-for-linux/#axzz4AWiLGVml

### CUDNN
Download CUDnn from here (registration for Nvidia dev program required) https://developer.nvidia.com/cudnn

Install it as follows

    tar xvzf tar xzvf cudnn-7.5-linux-x64-v5.0-ga.tgz
    cd cuda
    sudo cp include/cudnn.h /usr/local/cuda/include
    sudo cp lib64/libcudnn* /usr/local/cuda/lib64
    sudo chmod a+r /usr/local/cuda/lib64/libcudnn*
    echo 'export LD_LIBRARY_PATH=/usr/local/cuda:$LD_LIBRARY_PATH' >> ~/.bashrc
    echo 'export LD_LIBRARY_PATH=/usr/local/cuda/include:$LD_LIBRARY_PATH' >> ~/.bashrc
    echo 'export LD_LIBRARY_PATH=/usr/local/cuda/lib64:$LD_LIBRARY_PATH' >> ~/.bashrc
    source ~/.bashrc
   
I am unsure if the last two exports are actually required, but added them to be on the safe side. 
    
## Install opencv

### Recommended: Install opencv 2.4.8
Download from here: https://github.com/Itseez/opencv/releases/tag/2.4.8 and follow the instructions here http://docs.opencv.org/2.4/doc/tutorials/introduction/linux_install/linux_install.html#linux-installation

The cmake command depends on your system. For an older GT640 Graphics card I used:

    cmake -D CMAKE_BUILD_TYPE=Release -D CMAKE_INSTALL_PREFIX=/usr/local/opencv -D BUILD_TIFF=ON -D BUILD_EXAMPLES=ON -D CUDA_GENERATION=Kepler -D BUILD_NEW_PYTHON_SUPPORT=ON WITH_TBB=ON -D BUILD_NEW_PYTHON_SUPPORT=ON -D WITH_V4L=ON -D INSTALL_C_EXAMPLES=ON -D INSTALL_PYTHON_EXAMPLES=ON -D CUDA_ARCH_BIN=3.0 WITH_QT=ON -D WITH_OPENGL=ON -D ENABLE_FAST_MATH=1 -D CUDA_FAST_MATH=1 -D WITH_CUBLAS=1 ..

For a laptop dedicated 840M card I used:

    cmake -D CMAKE_BUILD_TYPE=Release -D CMAKE_INSTALL_PREFIX=/usr/local/opencv -D BUILD_TIFF=ON -D BUILD_EXAMPLES=ON -D CUDA_GENERATION=Auto -D BUILD_NEW_PYTHON_SUPPORT=ON WITH_TBB=ON -D BUILD_NEW_PYTHON_SUPPORT=ON -D WITH_V4L=ON -D INSTALL_C_EXAMPLES=ON -D INSTALL_PYTHON_EXAMPLES=ON -D CUDA_ARCH_BIN=5.0 -D WITH_OPENGL=ON -D ENABLE_FAST_MATH=1 -D CUDA_FAST_MATH=1 -D WITH_CUBLAS=1 ..

After doing make and sudo make install, I also did the following additional steps which are described on http://www.samontab.com/web/2014/06/installing-opencv-2-4-9-in-ubuntu-14-04-lts/. However, I don't know if this was really necessary:

    sudo gedit /etc/ld.so.conf.d/opencv.conf

add the following line to the (possibly empty) file that opens:

    /usr/local/lib

The run 
    sudo ldconfig

Add the following line to your .bashrc
export PKG_CONFIG_PATH=$PKG_CONFIG_PATH:/usr/local/lib/pkgconfig

Reboot computer

### Alternatively: Install opencv 2.4.13 (in my case the compilation failed, and 2.4.8 is recommended by lsd_slam any ways.)

If you want to try, follow the instructions here:

http://docs.opencv.org/2.4/doc/tutorials/introduction/linux_install/linux_install.html#linux-installation

Seems that there is a problem with QT for opencv versions other than 2.4.8. Here is a discussion about it:
https://github.com/tum-vision/lsd_slam/issues/30. It recommends to leave the QT option alone in the CMAKE command

The cmake command depends on your system. For a Laptop dedicated 840M card I used:

    cmake -D CMAKE_BUILD_TYPE=Release -D CMAKE_INSTALL_PREFIX=/usr/local/opencv -D BUILD_TIFF=ON -D BUILD_EXAMPLES=ON -D CUDA_GENERATION=Auto -D BUILD_NEW_PYTHON_SUPPORT=ON WITH_TBB=ON -D BUILD_NEW_PYTHON_SUPPORT=ON -D WITH_V4L=ON -D INSTALL_C_EXAMPLES=ON -D INSTALL_PYTHON_EXAMPLES=ON -D CUDA_ARCH_BIN=5.0 -D WITH_OPENGL=ON -D ENABLE_FAST_MATH=1 -D CUDA_FAST_MATH=1 -D WITH_CUBLAS=1 ..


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

This needs to be installed with the Ubuntu Python 2.7.6. The repository is already added as submodule. 


https://github.com/tum-vision/lsd_slam

Clone in your $ROS_PATH/src folder. Important: to build use rosmake, not catkin_make. 

### Some hints if compilation fails:

* The TUM guys' original repository contains a version which uses rosmake, not catkin_make. Details can be found here: https://github.com/tum-vision/lsd_slam
* The TUM repository also has a catkin branch. Here are step-by-step instructions to build the original tum repository catkin branch: http://visbot.blogspot.de/2014/11/tutorial-building-of-lsd-slam-on-ros.html
* 

## Install image_pipeline

This is required for camera calibration. Clone from here https://github.com/ros-perception/image_pipeline 
(make sure you checked out the indigo branch)

after cloning into your $ROS_PATH/src directory, do a catkin_make. If that fails with an error saying that OpenCV_DIR is not set properly, remove all subdirectories in $ROS_PATH/src/image_pipeline _except camera_calibration_. Then try catkin_make again. 



## Install py-faster-rcnn and caffe
Clone it from here: https://github.com/rbgirshick/py-faster-rcnn.git

follow the instructions on that page

### Install Python in a VirtualEnv. 

Here is a good decription about how to install Python in a virtual envronment, so that [you don't have t mess around with your current Pythn configutation: 
http://mbless.de/blog/2016/01/09/upgrade-to-python-2711-on-ubuntu-1404-lts.html

    
## Install caffe (Built-in Python 2.7.6 that comes with Ubuntu 14.04)
The py-faster-rcnn git actually contains a submodule with caffe that we use. Follow the instructions here: http://caffe.berkeleyvision.org/installation.html#compilation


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

### Using Python 2.7.6
The problem with using Python 2.7.6 is that when running py-faster-rcnn, the following error occurs:
    ImportError: libhdf5_hl.so.10: cannot open shared object file: No such file or directory

This can be fixed in two ways: 
* creating a symlink from /usr/lib/x86_64-linux-gnu/slibhdf5_hl.so.7 to /usr/lib/x86_64-linux-gnu/slibhdf5_hl.so.10, 
* installing anaconda python and adding <anaconda_dir>/lib to $LD_LIBRARY_PATH (the folder contains the .so files). However, in both cases, the following error occurs:
    
    KeyError: "Couldn't find field google.protobuf.GeneratedCodeInfo.Annotation.path"

So far, I have not found a way to fix this

