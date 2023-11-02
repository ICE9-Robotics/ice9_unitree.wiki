# Overview
The Go1 has four cameras, including one head camera, two side cameras (left and right) and one bottom camera. These are all stereo cameras from [Sunplusit](https://www.sunplusit.com/EN/Product/PcCamera):
```
$ lsusb
```

# UnitreeCameraSdk
UnitreeCameraSdk can be found in the `~/Unitree/sdk` folder in each of the Nano PCs.

The SDK provides a pre-compiled library as well as several c/c++ examples. Users can use these examples as the base to develop custom software, including ROS integration. 

# ROS integration
The ros package for these cameras can be found in the `Unitree` folder in each of the Nano PCs:
```
ls ~/Unitree/autostart/camerarosnode/cameraRosNode
```
However, the package only provides the code for pointcloud. To make use of the RGB feed, users are left alone to find their own solutions.

## pointcloud
To launch the pointcloud node, we suggest you to run the `startNode.sh` script. It will load the correct parameters and calibrations.
```
cd ~/Unitree/autostart/camerarosnode/cameraRosNode
./startNode.sh
```

## RGB image
The image feed of the camera is in `MJPG` format:
```
$ l4v2-ctl -d /dev.video --list-formats

```
This format is not well supported by the mainstream ros packages such as `usb_cam` or `video_stream_opencv`.

Fortunately, we found [mjpeg_cam](https://github.com/rsmohamad/mjpeg_cam) work well with these cameras. It requires no extra dependencies.

To install:
```
cd unitree_ws/src
git clone https://github.com/rsmohamad/mjpeg_cam.git
cd ..
catkin_make
```

To use:
```
source devel/setup.bash
roslaunch mjpeg_cam mjpeg_cam_run.launch
```