![image](https://github.com/user-attachments/assets/e20025c6-eff0-40c1-975b-08f5ee6c8e91)

## Goal
The objective of this practice is to implement the logic of a navigation algorithm for an autonomous vacuum cleaner by making use of the location of the robot. The robot is equipped with a map and knows it’s current location in it. The main objective will be to cover the largest area of ​​a house using the programmed algorithm. This algorithm is known as The Backtracking Spiral Algorithm (BSA), a coverage strategy for mobile robots based on the use of spiral filling paths; in order to assure the completeness, unvisited regions are marked and covered by backtracking mechanism. The BSA basic algorithm is designed to work in an environment modeled by a coarse-grain grid. BSA has been extended to cover, not only the free cells, but also the partially occupied ones.
## Development
## 🗺️ Map Structure and Grid

The map is loaded as a grayscale image representing the environment, where white pixels indicate free space and darker pixels indicate obstacles.

- **Map size:** 1012 x 1012 pixels  
- **Cell size:** 34 x 34 pixels  
- **Total number of cells:** Approximately 30 x 30

Each cell is identified by the coordinates of its center. The grid is visually overlaid on the map to help with tracking.

The `showMapGrid()` function draws horizontal and vertical lines every 34 pixels to build the visual grid.

### Free Cell Detection

Each cell in the map is analyzed to determine if it is traversable. A cell is considered free if there are no black pixels in its area (i.e., all pixels have non-zero values).

The `getFreeCellsCenters()` function scans the entire grid and stores the centers of free cells in a global list.

---

## 📍 Localization: Coordinate Transformation from Gazebo to Image

To represent the robot’s position on the pixel-based map, it is necessary to transform the metric coordinates (in meters) provided by Gazebo into the image’s coordinate system (in pixels). This process involves:

### 1. Coordinate System Definition

Gazebo uses a 3D world coordinate system measured in meters. In contrast, our map is a 2D image where the origin is the top-left corner and units are in pixels.

To convert between systems, we need:

- A **transformation matrix** that:
  - Rotates the axes if they are misaligned.
  - Applies a displacement (translation).
- A **scaling factor** that converts meters into pixels.

---

### 2. Transformation Process

This is done in the code using the `getPose2D()` function:

* `HAL.getPose3d()` retrieves the robot’s position in meters from Gazebo.
* A rotation of -π/2 radians (−90°) is applied to align world axes with map axes.
* A translation of (4.07, 5.65) meters is applied to correctly place the origin.
* Finally, a scale of 101.7 (px/m) is applied to convert meters into pixels.

---

### 3. How to Obtain the Scale Factor

The scale factor (in this case, 101.7) is not arbitrary. It is calculated experimentally:

* Choose two easily identifiable points on the map.
* Measure the distance between them in Gazebo (in meters).
* Measure the distance between them in the map image (in pixels).
* Use the formula:
`escala = distancia_pixeles / distancia_metros`

---
### 4. Inverse Transformation

If we want to convert from pixels back to meters:

* Invert the transformation matrix (`np.linalg.inv()`).
* Invert the scale (use `1 / 101.7`).

---

## 🧠 Path Creation: Route Planning Logic

One of the most important phases of the system is the **construction of the route** the robot will follow to explore all free cells in the environment. This process is carried out inside the `buildPath()` function and combines direct exploration with route planning using the BFS algorithm and a variation of the BSA algorithm.

The goal is to efficiently traverse all detected free cells, registering the path followed. When direct movement is not possible, the robot plans a route to another accessible area using search.

---

### ⚙️ General Structure

1. Initialize the list of free and returnable cells.
2. Start from the cell nearest to the robot.
3. While there are still free cells:

   a. Try to move forward in a straight line.  
   b. If movement is not possible, rotate, sometimes generating spiral-like patterns similar to BSA.  
   c. If the cell is blocked, use BFS to find a path to a returnable cell.

4. Register all visited cells in the `path`.

Due to the difficulty of implementing a complete BSA algorithm, this implementation includes several similar principles:

✅ Systematic exploration of adjacent cells.  
✅ Uses backtracking when no forward options are available.  
✅ Marks visited cells.  
✅ Stores “pending” cells (`return_cells`) to resume exploration later.

---

### Direct Exploration

The robot attempts to move in its current direction (`north`, `east`, `south`, `west`) using the `getFrontCoord()` function, which calculates the next cell based on direction.

If the cell is free:

* Update the current cell.
* Add it to the path.
* Remove it from `free_cell_centers`.
* Update the returnable cells.

If the robot cannot move forward, it rotates 90° clockwise using `changeDirection()`.

---

### Returnable Cells

When the robot explores from a cell, it may find adjacent free cells that haven’t been visited yet. These are stored as returnable cells to be accessed later if needed.

`return_cells = updateReturnCells(actualCell, free_cell_centers, return_cells, path)`

### Blockage Detection
A cell is considered blocked if it has no free neighbors. This is checked with the `cellBlocked(cell, free_cell_centers)` function.
When the robot is in a blocked cell, it must plan how to continue the exploration.

### Route Planning with BFS
If a blockage is detected, the robot uses Breadth-First Search (BFS) to find the shortest path to the closest returnable cell:

`nearest_return = findNearestReturnCell(actualCell, return_cells)`

`bfs_path = bfs(actualCell, nearest_return)`

If BFS finds a path:

* The robot follows the path cell by cell.

* Each intermediate cell is added to path and removed from free_cell_centers.

* The current cell is updated to the last in the path.

## ⚙️ PID Control
The robot’s motion is governed by a finite state machine (FORWARD or TURN) and two PID controllers:

* Linear velocity (V): Based on the distance to the target cell.

* Angular velocity (W): Based on the angular error between the desired direction and the robot's yaw.


`def PID_V(error, Kp=0.015)`

`def PID_W(target_angle, current_yaw, Kp=0.75)`

## 🔁 Main Execution Loop
The system runs in a while True loop where:

* The robot's pose is obtained.

* It decides whether to move forward or turn.

* PID outputs are applied to control movement.

* The map visualization is updated.

* The robot stops automatically when the path is complete.


## Videos

As can be seen in the video, the route is first planned and marked in red. The free cells are the blue cells and the orange cells are the return cells. The cells that sometimes appear purple are the BFS routes that are created when you are in a blocked cell.

Once the entire map is covered in red, i.e. the path has been completely created, the navigation starts marking in green the cells that the robot covers until all the green cells are left.


https://github.com/user-attachments/assets/c929e797-c66d-43af-9835-73cb5ec70a11

