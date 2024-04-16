To calibrate your camera(s), first generate a [target configuration file](https://github.com/rvp-group/ca2lib/wiki/Targets), gather your sensors/bag and run:
```bash
rosrun ca2lib stereo_recorder \
    -l <topic_camera_left> \
    -r <topic_camera_right> \
    -t <target.yaml> \
    -o <output folder>
```

After enough views of the calibration target are acquired, run the calibration

```bash
rosrun ca2lib calibrate_camera \
    -i <images folder> \
    -t <target.yaml> \
    -o <cam_results.yaml>
```

Onto the extrinsics!

To calibrate the LiDAR relative pose, follow the [calibration guide](https://github.com/rvp-group/ca2lib/wiki/LiDAR%E2%80%90Camera-Calibration) and run the following node

## Offline Calibration

We suggest following the offline method as it provides more control over the optimization procedure. The procedure is exactly the same in both cases, we just need a few more arguments to save the measurements on a file.
To run the calibration node, type:

```shell
rosrun ca2lib calibrate_lidar_camera \
    -c <camera_topic> \
    -i <cam_intrinsics.yaml> \
    -l <cloud_topic> \
    -t <target.yaml> \
    --output-planes <measures.txt>
```

Once you've acquired your measurements, you can execute the offline calibration node:

```shell
rosrun ca2lib calibrate_lidar_camera_offline \
    --input <measures.txt> \
    --output <lidar_in_cam.yaml> \
    --iterations <num_iter> \
    --threshold-inlier <inlier_th> \
    --huber <huber_th>
```





## Online Calibration

```shell
rosrun ca2lib calibrate_lidar_camera \
    -c <camera_topic> \
    -i <cam_intrinsics.yaml> \
    -l <cloud_topic> \
    -t <target.yaml> \
    -o <lidar_in_cam.yaml>
```

Finally, visualize your setup reprojections:

```shell
rosrun ca2lib visualize_lidar_in_camera \
    -c <camera_topic> \
    -i <cam_intrinsics.yaml> \
    -l <cloud_topic>
    -e <lidar_in_cam.yaml>
```