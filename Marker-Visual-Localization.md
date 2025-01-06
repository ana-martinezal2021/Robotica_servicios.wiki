![image](https://github.com/user-attachments/assets/1d8640ca-656d-4d2c-8974-b4e31c021608)

## Goal
The objective of this exercise is to determine the position and orientation (pose) of a robot in a 2D space by identifying and analyzing visual markers, specifically AprilTags. This task entails employing computer vision techniques to detect the tags within the robot's environment and utilizing mathematical methods to calculate its relative pose in relation to the identified tags.

## Developmet
The development followed for this practice is as follows:

### Beacon Detection
For the detection of the beacons we use the pyapriltags library. AprilTags are fiducial markers similar to QR codes, designed for reliable detection and accurate pose estimation. These markers consist of a binary grid with a unique pattern encoding a unique identifier. The detection process is divided into three main stages:

**Preprocessing**: Filtering the image and identifying regions likely to contain AprilTags.

**Decoding**: Analysing the binary pattern to extract the unique identifier from the tag.

**Pose estimation**: Calculate the pose in 6 degrees of freedom (6-DoF) of the marker with respect to the camera.

It is also necessary to calibrate the camera with the appropriate intrinsic parameters for an accurate estimation of the pose.

For this first part we use the code provided in the documentation with some additions to the beacon detection function in order to obtain the corners of the beacons in 2D and their location in the world (3D).

`tag_corners_2d.append(r.corners)`

 `tags_3d = str(r.tag_id)`

 `tags_positions_3d.append(tags["tag_"+tags_3d]['position'])`

### Transformation Matrices
**matrix_beacon2camera**

The first matrix we need to obtain is the one from the beacon to the robot's camera. For this we use the solvePNP method of OpenCV, which has the flag cv2.SOLVEPNP_IPPE_SQUARE. This flag is specific to use in this case where beacons or marks are used. 

`_, rvec, tvec = cv2.solvePnP(
        tag_corners, img_tag_corner, matrix_camera, dist_coeffs, flags=cv2.SOLVEPNP_IPPE_SQUARE
    )`

In addition, because the axes of the beacons and the camera are different, rotations must be applied. In this case there are two rotations of -90º in Z by -90º in X.

**matrix_world2beacon**
## Peculiarities
## Video
