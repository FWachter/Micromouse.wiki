# __MATLAB Implementation__

MATLAB was used in order to prototype the algorithms that will later be implemented in C++. Below are some instructions on how to use the MATLAB files included in this repo. If you run into any issues, please check the __Troubleshooting__ section at the bottom of this page for potential solutions.

# Overall Understanding

A* algorithm is used in order to generate an initial solution for the shortest path between a given start and target location. This path can be further optimized using a convex decimator in order to cut corners which can then be fit to a polynomial in order to generate a smooth path. All of these algorithms have been implemented into a MATLAB structure, which can be found [here](https://github.com/FWachter/Micromouse/blob/master/astar/AStar_Structure_Fast.m "A* Algorithm").


## Creating Maps
Micromouse maps can be created using the [Map Generator](https://github.com/FWachter/Micromouse/blob/master/maps/mapGenerator.m "Map Generator") which allows the user the determine the map size, legend, move criteria (explained below), and target/start/obstacle locations. 

---

#### _Running the Map Generator_
The map generator can be initiated by running the [runMapGenerator.m](https://github.com/FWachter/Micromouse/blob/master/maps/runMapGenerator.m "Initiate Map Generator") script or by using the following command line input:

```
runMapGenerator
```

#### _Input Map Size_
After running the script or entering the command shown above, the user will be asked for the desired map size. Please enter integers, inputs of type _double_ will be floored. 

```
Size of Map (X): 
Size of Map (Y):
```

#### _Input Map Movement Criteria_
Next, the user will be asked what map criteria should be used. An input of _1_ indicates that the A* algorithm will only move orthogonally when attempting to find an optimal path, while an input of _2_ indicates that the A* algorithm will move both orthogonally and diagonally when attempting to find an optimal path.

```
Set the map criteria (listed below)
  1: Orthogonal movements
  2: Orthogonal and diagonal movements

Criteria (1 or 2):
```

#### _Customize Legend or Use the Default_
The user will then be asked if they would like to customize the legend for obstacles/target/start location(s). Input `y` if you would like to customize the legend. The default values for the legend is shown below in the __Default Map Legend__ section.

```
Would you like to customize the legend? (y/n) 
```

#### _Inputting Obstacles/Target/Start Location(s)_
A figure will appear and the cursor will turn into a crosshair when in the map axes. The user will be asked to click on the target location, click the locations of the obstacles (right click in order to place the final obstacle), and the start location.

```
Please select the target location using the left mouse button
```

```
Please select obstacle locations using the left mouse button, to select the last obstacle use the right mouse button
```

```
Please select the start location using the left mouse button
```

#### _Exporting Data_
At the end of this process, a dialog box will appear allowing the user to determine the location where the map will be saved. Each map contains the following components:

* Legend (for obstacles, target, start, and free spaces)
* Criteria (1 for orthogonal movements only, 2 for both orthogonal and diagonal movements)
* Data (contains the obstacles, target, and start locations in an array)

After creating the map and saving the location, the user will be asked if they would like to load the map into the workspace. Enter `y` if you would like to load the map into the workspace.

```
Would you like to load the map into the workspace? (y/n) 
```

The newly created map will then be displayed to the user. An example of an output map can be seen below:

<p align="center">
  <img src="https://github.com/FWachter/Micromouse/blob/master/astar/solutionImages/MapGenerator_Output.png" height="300px"/>
</p>
>                 Red: Obstacles      Green: Target Location     Blue: Start Location

---

### Loading Maps into the Workspace
Maps can loaded into the workspace by either drag-and-dropping the file into the command window, or using the load() functions. To use the load function, you will need to know the path of the where the map is located. Use the command shown below, replacing \<path\> with the path of the map.

```
load('<path>');
```

---

### Retrieving Map Contents
The map will be saved as a `.mat` file, and when brought into the workspace, will have the name `map`. The components of the map can be retrieved using by typing the following into the command line:

```
map.legend % display the legend for the map
map.criteria % display the move criteria for the map
map.data % display the obstacle/target/start location(s)
```

---

### Default Map Legend
Below shows the default legend that will be used if the user does not choose to customize it.

```
obstacles = -1
target = 0
start = 1
freeSpace = 2
```

---

# Running A* Algorithm
There are three different versions of the A* algorithm included in this repo. All of them are the same algorithm, but the first version is done in a script file, the second using MATLAB structure, and the third is also a MATLAB structure but has been optimized in order to generate a solution quicker. User the third file, `AStar_Structure_Fast.`, since this file has the most functionality. An example solution from using this file can be seen below:

<p align="center">
  <img src="https://github.com/FWachter/Micromouse/blob/master/astar/solutionImages/AStarOutput_Agression3.png" height="400px"/>
</p>

### Example Script
This [example script](https://github.com/FWachter/Micromouse/blob/master/exampleScript.m "Example Script") is a simple script that gives an example of how to interface with the A* algorithm class.

### Run the Algorithm
The A* algorithm was implemented into a MATLAB structure and can be found [here](https://github.com/FWachter/Micromouse/blob/master/astar/AStar_Structure_Fast.m "A* Algorithm Structure"). In order to work with the MATLAB structure, the user can use [this script](https://github.com/FWachter/Micromouse/blob/master/astar/AStar_Run.m "Run Algorithm") or use the following commands. 
```
astar = AStar_Structure_Fast;
load('<path>');
astar.runMap(map.data,map.criteria);
```
> Replace \<path\> with the path to the `.mat` file
> Please note that all the relevant information and functions from the structure have been stored into the `astar` variable. If you change the variable name to something else, you must change `astar` with whichever name you assigned the structure for the following code snippets.

If the user decides to use the run script, uncomment the desire map in the _Uncomment the desire map_ section, or input your own map using the command shown above in the __Loading Maps into the Workspace__ section.

The command shown above and the run script will both output a figure showing the map with obstacles/target/start location(s) along with the A* solution. 

#### _Get Path Arrays_
The solution, convex decimator solution, and smooth path solution are stored in the `planner` substructure. Use the following commands to retrieve the paths:

```
astar.planner.solution % A* solution path
astar.planner.cornerCutPath % Convex decimator path
astar.planner.smoothPath % Smoothed polynomial path
```

#### _Display Optimized Solution_
The user can also display the convex decimator solution and the smoothed polynomial solution on the figure using the commands shown below:


```
astar.displayCutCornerPath; % show the convex decimator solution
astar.displayOptimizedSolution; % show the smoothed polynomial solution
```

#### _Remove Paths from Figure_
The solution, convex decimator solution, and the smoothed polynomial can also be removed from the figure using the following functions:

```
astar.removeSolution; % Remove A* solution
astar.removeCutCornerPath; % Remove convex decimator solution
astar.removeOptimizedSolution; % Remove smoothed polynomial solution
```

#### _Re-Display A* Solution_
To re-display the original solution, use the following command:


```
astar.displaySolution; % Display A* solution
```

#### _Display Direction Field_
The movements that need to be taken by robot can be displayed using a 3D bar graph where a height of 1 represents movement in the positive y direction, 2 for movement in positive x direction, 3 for the negative y axis, and 4 for the negative x axis. This is displayed by running the following function:

```
astar.displayDirectionField
```

#### _Adjust Optimized Path Aggression_
The aggression of the optimized path on turns can be changed by running the following function:

```
astar.changePathAgression
```

The user will be asked to input a new path aggression, and the solutions displaying on the figure will be updated. This aggression value represents what order of a polynomial will be fitted to the convex decimator solution. Lower values will produce more aggressive turns. Below is an example of three different aggression values for a given solution. The aggression values for the graphs below are 3 (top left, third-order polynomial), 4 (top right, fourth-order polynomial), and 5 (bottom, fifth-order polynomial).

<p align="center">
  <img src="https://github.com/FWachter/Micromouse/blob/master/astar/solutionImages/AStarOutput_Agression3.png" height="230px"/>
  <img src="https://github.com/FWachter/Micromouse/blob/master/astar/solutionImages/AStarOutput_Agression4.png" height="230px"/>
  <img src="https://github.com/FWachter/Micromouse/blob/master/astar/solutionImages/AStarOutput_Agression5.png" height="230px"/>
</p>
>     Blue: A* Solution | Magenta: Convex Decimator Solution | Black: Polynomial Solution


# Helpful Links

To get a better understanding on how the A* algorithm works, please take a look at the following code on [MATLAB's File Exchange](http://www.mathworks.com/matlabcentral/fileexchange/26248-a---a-star--search-for-path-planning-tutorial "A* Tutorial")

# Troubleshooting

#### Running the files from command line isn't working!
**_Cause_**: The files from this repo are not in your current MATLAB path.  
**_Solutions_**: Update the [MATLAB path](http://www.mathworks.com/help/matlab/ref/addpath.html "How to Add Files to MATLAB Path") to include the files from this repo, or change the current folder to the folder containing the files in this repo (Linux commands can be used in the MATLAB command line in order to change directories)