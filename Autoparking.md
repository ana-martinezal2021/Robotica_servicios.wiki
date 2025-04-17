
![image](https://github.com/user-attachments/assets/ecb11918-0826-4328-b51a-8fc9eb175fe2)

# Goal

The objective of this practice is to implement the logic of a navigation algorithm for an automated vehicle. The vehicle must be able to drive along a street, identify available parking spaces, and perform the parking maneuver without colliding with other vehicles or leaving the road.

# Developmet

The development of the practice consists of the following code sections:

## SVD to detect street orientation

This section is responsible for determining the predominant orientation of the road using Singular Value Decomposition (SVD), a common data analysis technique for extracting principal directions from sets of points.

The system takes laser scanner readings from three positions: front, rear and right. These readings, expressed in polar coordinates (angle and distance), are transformed into Cartesian coordinates. SVD is then applied to the points detected by each laser to extract the dominant directional vector.

The magnitude of the associated singular value indicates how linear the detected points are: the larger the magnitude, the more defined the road or wall. The laser with the highest singular value is selected to determine the most reliable direction. Finally, this direction is compared with the current orientation of the vehicle (extracted from the GPS) to calculate the overall angle of the road in relation to the vehicle.

This angle is essential for adjusting the orientation of the car and for future parking manoeuvres, so that all decisions are made with respect to the axis of the road.

## Correction of the car's orientation

Orientation correction is essential to keep the vehicle aligned with its intended path, especially when navigating between parked cars or approaching an available parking spot. In this implementation, a proportional (P) controller is used to minimize the error between the vehicle’s current orientation and a target direction, typically aligned with the street. This angular error is normalized within the range 
[
−
𝜋
,
𝜋
]
, ensuring smooth and continuous rotation without abrupt jumps when crossing ±180 degrees.

While searching for a parking space, the vehicle moves forward while scanning its surroundings using laser sensors. If a safe distance is detected to the sides and front (greater than 1.3 meters), it slowly approaches the parked cars using a distance-based proportional controller (`p_aproach_controller()`). This controller adjusts the angular velocity to keep the vehicle straight and centered, avoiding drifts that could compromise the upcoming parking maneuver. As the vehicle approaches the cars, it also aligns itself with the predominant street direction, estimated via Singular Value Decomposition (SVD) applied to laser data. This ensures the vehicle maintains a natural orientation relative to its surroundings.

Once a suitable spot is detected and the parking maneuver begins, the system continues correcting orientation both while reversing and moving forward. In the functions `reverse_correction()` (reverse while correcting orientation) and `forward_correction()` (advance with orientation recovery), the vehicle compensates for any angular deviation by adjusting its angular velocity during movement. This keeps the vehicle aligned with the available space and minimizes the risk of collisions or misalignment during the parking process.

## Parking space detection

### Detection with laser angle range

While the car is travelling in a straight line, the system constantly monitors the data from the right-side laser (usually the one pointing towards the kerb) to detect available parking spaces.

The angle range analysed is -45° to 45°, which covers a wide area to the sides of the vehicle. If all measurements within this range exceed a certain distance threshold (e.g. 7 metres), it is assumed that there is a sufficiently large and clear parking space.

This distance threshold is adjustable and can be adapted to the size of the vehicle or the surrounding conditions. When a valid space is detected, the system generates an event that interrupts the car's normal driving and activates the parking manoeuvre logic.

### Detection by rectangular area

The `spot_obstacles()` method is designed to detect whether there is an obstacle in a specific area to the right side of the vehicle, using data from the right-side laser sensor. Instead of checking all distance values from the sensor or relying on a general distance threshold, this method defines a rectangular region in space (based on coordinates in the vehicle's local reference frame) and checks whether any point detected by the laser falls within that region.

1. The right laser values are obtained using HAL.getRightLaserData().values.

2. These data points are then transformed from polar coordinates (distance and angle) into Cartesian coordinates (x, y) using the `parse_laser_data()` function.

3. All resulting points are iterated through, and the method checks if any of them fall within the defined area.

4. If any point is found inside the region, it is considered that there is an obstacle present (such as a parked car), and the function returns False.

5. If there are no points within the area, the space is assumed to be empty, and the function returns True, which could be interpreted as a potentially available parking spot.



## Parking manoeuvres

Once the vehicle detects a suitable gap on the right side of the street, it enters the parking phase. This stage is composed of a structured sequence of movements intended to position the vehicle precisely and safely within the parking space. The maneuver begins with the `reverse_turn()` function, which initiates a controlled backward turn of approximately 40 degrees to the left. This movement introduces the rear of the vehicle into the parking gap at an angle that facilitates alignment with the curb or boundary of the space.

Following this entry, the `reverse_correction()` (reverse while correcting orientation) function takes over. In this phase, the vehicle continues to reverse while applying orientation corrections based on the angular difference between its current yaw and the target (usually aligned with the street or curb). Crucially, the function continuously monitors data from the rear laser sensors. If valid laser readings are available, the vehicle checks the minimum detected distance to ensure it does not approach obstacles too closely. If an object is detected within the defined safety threshold, the vehicle immediately stops to prevent collision.

However, if no valid laser data is detected, the system relies on a timeout strategy. A maximum reverse duration is enforced, after which the vehicle stops regardless of its position. This fail-safe mechanism ensures that the vehicle does not continue moving blindly and provides a safety net in the absence of reliable sensor input.

Next, the vehicle may execute the `forward_correction()` (advance with orientation recovery) function. In this final adjustment phase, the vehicle slowly moves forward while correcting its heading if it detects deviation from the desired orientation. Similar to the previous step, front laser sensors are used to detect the presence of obstacles. If valid data is present and an obstacle is detected within a certain threshold, the vehicle halts. If no valid laser data is available, the system again relies on a maximum forward motion time to prevent uncontrolled movement.

These intelligent behaviors—based on the presence or absence of valid laser data—allow the vehicle to adapt safely to uncertain environments, such as areas with missing or unreliable sensor feedback. By combining sensor-based control with time-based safety constraints, the system ensures robust and secure parking performance even under imperfect perception conditions.

### 
## Video

* Normal case (front and rear cars)

[Screencast from 2025-04-15 19-12-49.webm](https://github.com/user-attachments/assets/3b04361c-7440-4330-8a14-6699a9932bc1)

* Normal case with car rotated (front and rear cars)

[Screencast from 2025-04-15 19-15-40.webm](https://github.com/user-attachments/assets/891664d9-ab23-41aa-9c24-3ba69d8688de)

* No cars infront of the parking spot

[Screencast from 2025-04-15 19-27-37.webm](https://github.com/user-attachments/assets/f1281c6d-6231-4eae-9b7c-05ece1291563)

