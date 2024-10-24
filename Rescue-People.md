
![image](https://github.com/user-attachments/assets/1c6662d7-4303-4ee3-8072-93e8fad53677)

## Goal
The objective of this exercise is to implement the logic that allows a quadrotor to recognize the faces of lost people and save their location for a later rescue maneuver.

Mainly the handling of different types of coordinates such as UTM or GPS, the facial recognition based on Haar Cascades of OpenCV and the most optional algorithm for the search path. 

## Developmet
The development followed for this practice was as follows:
1. To find out the coordinates corresponding to the area of the victims in the Gazebo format since they were given to us in GPS format.

For this I have used one of the pages of the statement to convert coordinates to different units. I converted the GPS coordinates of the victims and the origin of the boat to standard UTM coordinates and then subtracted them to obtain the coordinates of the resulting vector in Gazebo. Because the axes of the Gazebo world are changed we must take the value of y as negative, resulting in the coordinates of the victim zone at (30,-40).

2. Create a function that would be in charge of obtaining the route to be followed by the drone in the search for people.

In my case I have opted for an increasing square spiral with the drone as the starting point. This has been because if we put ourselves in situation, we are not aware of the location of the victims, therefore we must start with the coordinates that we know are close to them; and from there, go expanding to cover all the possible search space. In this way we ensure that we do not overlook any victims due to a poorly planned route.

3. Create the face detection using Haar Cascades from opencv.

In this case the OpenCV detection method is used, passing the image frame from the drone's belly camera. This method gives the option to use parameters such as the number of neighbors, the minimum and maximum size of the objects to be detected and the scale factor, which I have modified to achieve a better detection. 

As a result of this detection we had to have a record of the number of people found and to make sure that these detections corresponded to different people, I used a position check to rule that a new victim has been found if it is at least 2 meters away from the others. This check is necessary as the drone passes over each person more than once and if it is not done it would take the same person as several.

4. Show the GPS coordinates of the victims for rescue.

To do this it has been necessary to first create a function to pass the coordinates from Gazebo to UTM taking as reference the UTM coordinates of the boat. Then, another function is created to convert the UTM coordinates to GPS (latitude and longitude) in order to display them when each victim is detected.

5. Finally, we had to simulate that the drone ran out of battery.

To do this, we had to take 8 minutes as a reference and when that time was reached the drone had to return to the base and land.

## Peculiarities
During the development, difficulties have been faced such as obtaining the correct spiral movement or face detection; for the latter it has been necessary to test parameters, remove the equalizer from the image histogram and vary the height of the drone for correct detection. Furthermore, when detecting faces it has been necessary to continuously rotate the image of the ventral camera since the OpenCV method had difficulties with certain angles, so we passed the rotated image several times until we achieved a complete 360º rotation, giving it more likely to detect a face.

## Video

https://github.com/user-attachments/assets/c4eb7851-2198-414e-98d5-050badf18f4e

