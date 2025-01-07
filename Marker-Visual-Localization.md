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

### Definition Of Beacon Corners

The labels have their own reference system which can be seen below:

![WhatsApp Image 2025-01-06 at 21 28 28](https://github.com/user-attachments/assets/b2300053-ad70-4707-b5a4-717bbea3fcae)

And according to OpenCV, the corner positions are specified as follows:

```python
x, y, z = tag_width, tag_height, 0

corners = np.array(
    [
        [-x / 2, y / 2, z],
        [x / 2, y / 2, z],
        [x / 2, -y / 2, z],
        [-x / 2, -y / 2, z],
    ]
)

```

### Transformation Matrices

**matrix_beacon2camera**

The first matrix we need to obtain is the one from the beacon to the robot's camera. For this we use the solvePNP method of OpenCV, which has the flag cv2.SOLVEPNP_IPPE_SQUARE. This flag is specific to use in this case where beacons or marks are used. 

`_, rvec, tvec = cv2.solvePnP(
        tag_corners, img_tag_corner, matrix_camera, dist_coeffs, flags=cv2.SOLVEPNP_IPPE_SQUARE
    )`

Outputs from solvePnP:

_rvec_: Rotation vector (Rodrigues format) from the tag to the camera.

_tvec_: Translation vector from the tag to the camera.

It should be noted that the matrix returned by solvePNP is from camera to beacon. That is why to really have the desired matrix we must do the inverse of the matrix it gives us.

In addition, because the axes of the beacons and the camera are different, rotations must be applied. In this case there are two rotations of -90º in Z by -90º in X.

**matrix_world2beacon**

The second matrix is the one that relates the coordinates in the gazebo world to those of the beacon. In this case the matrix is obtained with the position and orientation of the beacons thanks to the code added in the initial detection function. In addition, a rotation around Z of the orientation angle of the beacons has to be performed.

**matrix_world2camera**

Finally, we obtain the matrix that gives us the relationship we need between the gazebo world, which is where the robot is located, and the camera through which the beacons distributed around the house are detected.

For this, all we have to do is multiply the two previous ones in the following order to obtain the correct matrix:

`        matrix_world2camera = np.dot(matrix_world2beacon, matrix_beacon2camera)
`

### Navigation

For navigation, a simple code is used which is based on commanding random values between -1 and 1 for the angular velocity and between 0 and 0.5 for the linear velocity. In case of missing a waypoint detection, the robot stops and turns on itself until it detects a waypoint again. Due to the lack of lasers or bumpers the navigation is pseudo-random.

### Main

The following is done in the main loop:
1. Call the detect_tag function, which detects the AprilTags in the image, returns their corners in 2D and their positions in 3D using the configuration information loaded from the YAML file.

2. It checks if a tag is being detected so that if it is not, it performs the search turn mentioned in the navigation.

3. Each detected Waypoint is processed. If beacons are detected, the code enters a loop that processes each beacon:

> - It obtains the 3D coordinates of the beacon corners in its own reference frame.

> - The orientation angle (tag_angle) of the beacon is extracted and the position on the z-axis is updated to 0.8 metres (fixed height of the beacons).

> - The three transforms are calculated.

> - The estimated orientation and position are extracted:

> > > _pitch_pos_: Pitch angle calculated from the transformation matrix.

> > > _yaw_pos_: Horizontal yaw angle.

> > > _position_: Position of the camera in three-dimensional space.

> - The navigation function is called, which adjusts the robot velocities and displays the estimated position in the GUI.

## Video

https://github.com/user-attachments/assets/92d1f9a6-67e2-40c0-af96-29e58c4b4786

