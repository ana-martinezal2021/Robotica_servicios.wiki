
![image](https://github.com/user-attachments/assets/7348e0aa-7a85-422c-8c45-65034158d6bc)

## Goal
The goal of this exercise is to develop the logic that enables a logistics robot to transport shelves to their designated locations using its current position. The robot is equipped with a map and is aware of its exact location on it. The primary aim is to determine the shortest route to accomplish the task efficiently, utilizing the Open Motion Planning Library (OMPL).

## Development

* To reset the map to the original state:

`reset_map(orig_map)`

The function reset_map takes a 3D array (orig_map) representing a map as input and processes it to create a 2D grayscale representation (old_map).

* Obtaining 2D data:

`getPose2D()`

The getPose2D function calculates the 2D position of a robot in a transformed and scaled coordinate system. It first retrieves the robot's original coordinates (x, y) using HAL.getPose3d(). Next, it applies a transformation matrix to reflect and translate the coordinates to a new reference frame. The transformed coordinates are then scaled using predefined factors to fit a specific resolution. Finally, the function returns the resulting position as a tuple (pose2d_x, pose2d_y).

`getGoals2D()`

The getGoals2D function converts a list of 3D goals (goals3D) into a transformed and scaled 2D coordinate system. For each goal, it extracts the original coordinates (x, y), represents them in a 3D homogeneous vector, and applies a transformation matrix to reflect and translate the coordinates to a new reference frame. The transformed coordinates are then scaled using predefined factors to fit the desired resolution. Finally, the resulting 2D positions, represented as pairs (goal2d_x, goal2d_y), are appended to the goals2D list.

* Expansion of obstacles:

`expandObstacles(src_map)`

The expandObstacles function modifies a given map (src_map) by expanding obstacles through an erosion operation. It defines a rectangular structuring element of size (2 * erosion_size + 1, 2 * erosion_size + 1) centered on (erosion_size, erosion_size), where erosion_size is set to 2. This structuring element is created using OpenCV’s cv.getStructuringElement. The function then applies the erosion operation with this element to the input map using cv.erode, effectively shrinking free space and enlarging obstacle boundaries. The resulting map, with expanded obstacles, is returned as erosion_dst.

* Obtaining the plan using OMPL:

`plan(pose2d,goal)`

The plan function uses the OMPL library to compute a path from a robot's starting position (pose2d) to a specified goal. It first defines a 2D state space (SE2StateSpace) bounded by dimensions and configures a state validity checker (isStateValid) to ensure feasible paths. The robot's start and goal states are set with specified positions and orientations. A problem instance (ProblemDefinition) is created and linked to the state space. The RRT* planner is then initialized, configured, and tasked with solving the problem within a 5-second time limit. If a solution is found, it attempts to draw the path and either returns the solution path or an error if drawing fails.

`isStateValid(state)`

The isStateValid function checks if the robot's current state (position and orientation) results in a valid, collision-free configuration. It first determines the robot's width and height based on the comeback variable and calculates the rectangle's center and vertex coordinates. It then rotates the vertices of the rectangle based on the robot's orientation (theta) using a rotation matrix. The function calculates the bounding box of the rotated rectangle and iterates through the pixels within this box to check for collisions with obstacles in the expanded_map. If any point within the rotated rectangle collides with an obstacle (i.e., a point in the map with a value less than or equal to 105), the state is marked as invalid. The function draws the rectangle on the map, indicating whether the state is occupied or not, and returns True if the state is valid (no collisions), or False if invalid.

`create_numpy_path(states)`

This function processes a multiline string (states), where each line contains two space-separated values. It first splits the string into individual lines and calculates the number of lines (excluding the last one). Then, it initializes a NumPy array with the shape (length, 2) to store the extracted values. For each line, it splits the line by spaces, converts the first and second values to floats, and stores them in the corresponding row of the array. Finally, it returns the populated array, which contains pairs of floating-point values from the input string.

`draw_path(solution_path, dimensions, goal)`

The draw_path function takes a solution_path, the dimensions of the environment, and a goal as inputs. It first converts the solution_path into a matrix format using printAsMatrix() and then creates a NumPy array representation of the path with the create_numpy_path function. The function checks if the goal has been reached using isGoalReached(), and if not, it returns -1. If the goal is reached, the path is displayed using the GUI.showPath() function.

`isGoalReached(solution_path, goal)`

The isGoalReached function checks if the robot has reached the goal based on the final state of the solution path. It first verifies if the solution_path is valid. Then, it converts the path into a NumPy array and retrieves the last state (the robot's final position). The goal's coordinates are unpacked from the tuple, and the Euclidean distance between the last state and the goal is calculated. If the distance is less than or equal to a threshold (4 units), it returns True, indicating the goal has been reached. Otherwise, it returns False.

* Obtaining the plan in 3D:
 
`getPath3D(path2d)`

The getPath3D function converts a list of 2D points (path2d) into 3D coordinates. For each 2D point, it applies a transformation matrix to map the 2D coordinates to a new reference frame. The function first defines a transformation matrix and calculates its inverse to convert 2D coordinates back to the 3D space. It then scales the 2D point coordinates using predefined scaling factors to adjust for resolution. The point is then transformed using the matrix to obtain its corresponding 3D coordinates. Finally, the 3D points are appended to the path3D list.

* Navigation and alligment with shelves:

`navigation(solution_path)`

This function controls a robot's movement along a path based on a given solution_path. It first checks if the path is defined. The robot's current position and orientation (x, y, theta) are retrieved, and the direction towards the next goal is calculated using atan2 to find the angle to the goal. The difference between the current orientation (theta) and the goal direction (angle) is computed, and this difference is adjusted to stay between -π and π. The function uses proportional control to adjust the robot's angular and linear velocities, with defined constants K_angular and K_linear for tuning. The robot first rotates to align with the goal (state 0) and then moves towards it (state 1), adjusting velocities until it reaches the goal or a specified threshold distance. When the goal is reached, the function returns to state 0. The function handles both angular and linear velocities, ensuring smooth movement towards the goal.

`alligmentWithShelves()`

The alligmentWithShelves function ensures that the robot's orientation aligns with a desired target, specifically rotating the robot to an orientation of π radians. It first calculates the robot's current yaw (theta), adjusts it to the range of -π to π, and then computes the difference between the current orientation and the target (π). The function uses proportional control to adjust the robot's angular velocity based on the orientation error, with a control gain (K_angular) applied. If the difference in orientation is larger than a threshold (0.01 radians), the robot rotates with an angular velocity limited to between -0.1 and 0.1. Once the robot is sufficiently aligned (within the threshold), the angular velocity is set to zero, indicating alignment is achieved.

* Main:

First, it loads and processes the map, then expands obstacles to account for the robot's dimensions. It calculates the goals' 2D coordinates and plans a path to a specific goal. If no valid path is found, it retries until a solution is obtained. Once the path is calculated, the coordinates are converted to 3D, and the robot navigates along this path using a state machine. The robot moves to the target, aligns itself with the shelves, lifts or puts down the shelf as necessary, and finally returns to its starting position after completing the task. The process continues in a loop until the task is completed or an error occurs.

## Videos


https://github.com/user-attachments/assets/4525e1d8-8fb0-4b57-b69e-108709fe127d


https://github.com/user-attachments/assets/31dbf18b-e920-4d3d-a60f-1126b0aadbff

