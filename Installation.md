
This repo builds on the following projects:

1. opencv (version 2.4.8)
2. lsd_slam ()
3. caffe
4. py-faster-rcnn
5. Robot Operating System (indigo)

These will all be accessed within ROS via a wrapper package. For building these things, it is crucial to use different python libraries. 

* opencv: Ubuntu built-in Python 2.7.6
* lsd_slam: Ubuntu built-in Python 2.7.6
* caffe: Anaconda Python 2.7.6
* py-faster-rcnn

## Install opencv

git clone 

## Install lsd_slam

## Install caffe

For this, it is important to have the anaconda python version installed. Also, it is necessary to have the paths set as follows:

    export ANACONDA_PATH=<path/to/anaconda>
    export PATH="$ANACONDA_PATH/bin:$PATH"
    export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:$ANACONDA_PATH/lib
    export LD_LIBRARY_PATH="/lib/x86_64-linux-gnu:$LD_LIBRARY_PATH"


## py-faster-rcnn

