
![image](https://github.com/user-attachments/assets/ecb11918-0826-4328-b51a-8fc9eb175fe2)

# Goal

The objective of this practice is to implement the logic of a navigation algorithm for an automated vehicle. The vehicle must be able to drive along a street, identify available parking spaces, and perform the parking maneuver without colliding with other vehicles or leaving the road.

# Developmet

The development of the practice consists of the following code sections:

## SVD to detect street orientation

This module uses Singular Value Decomposition (SVD) to estimate the predominant direction of the road the vehicle is on. Data is collected from the right, front and rear lasers and converted to Cartesian coordinates. The SVD is then applied to each data set to obtain the main direction vector. The laser with the largest singular value (indicating the highest linear consistency in the data) is selected as the most reliable. Finally, the global road angle is calculated by combining this direction with the current orientation of the vehicle.

## Correction of the car's orientation

## Parking space detection

## Parking manoeuvres

### 
## Video



