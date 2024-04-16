While calibration can be carried out by directly feeding live data through ROS, we strongly discourage this approach.
We suggest doing recording the appropriate calibration sequences prior to the calibration itself.

Be sure to record many cases both for [Camera Intrinsics](https://github.com/rvp-group/ca2lib/wiki/Camera-Calibration) and for [LiDAR-Camera](https://github.com/rvp-group/ca2lib/wiki/LiDAR%E2%80%90Camera-Calibration) calibration procedures.

Once the calibration bags are ready, we can start the calibration toolbox!

## Docker

We suggest running `ca2lib` using Docker. Simply `cd` into the repository and build the Docker image:
```shell
git clone git@github.com:rvp-group/ca2lib.git
cd ca2lib
./docker/build.sh
```

To finally start the container, simply:

```shell
./docker/run.sh <DATA-DIR>
```

## Build from source
We were not able to discourage you!

Assuming you already have ROS Noetic installed (if not, refer to [this guide](https://wiki.ros.org/noetic/Installation)), install the requirements:

```bash
sudo apt-get install -y \
    libspdlog-dev
```

Clone the repository inside your catkin workspace and build the package.

```bash
cd catkin_ws/src
git clone git@github.com:rvp-group/ca2lib.git
cd ..
catkin build ca2lib
```
