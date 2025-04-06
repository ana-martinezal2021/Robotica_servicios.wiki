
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

## Parking space detection

## Parking manoeuvres

### 
## Video



