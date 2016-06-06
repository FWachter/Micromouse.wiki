# MATLAB Implementation

MATLAB was used in order to prototype the algorithms that will later be implemented in C++. Below are some instructions on how to use the MATLAB files included in this repo. If you run into any issues, please check the __Troubleshooting__ section at the bottom of this page for potential solutions.

## Overall Understanding

A* algorithm is used in order to generate an initial solution for the shortest path between a given start and target location. This path can be further optimized using a convex decimator in order to cut corners which can then be fit to a polynomial in order to generate a smooth path. All of these algorithms have been implemented into a MATLAB structure, which can be found [here](https://github.com/FWachter/Micromouse/blob/master/astar/AStar_Structure_Fast.m "A* Algorithm").


## Creating Maps
Micromouse maps can be created using the [Map Generator](https://github.com/FWachter/Micromouse/blob/master/maps/mapGenerator.m "Map Generator") which allows the user the determine the map size, legend, move criteria (explained below), and target/start/obstacle locations. 

#### Running the Map Generator
The map generator can be initiated by running the [runMapGenerator.m](https://github.com/FWachter/Micromouse/blob/master/maps/runMapGenerator.m "Initiate Map Generator") function, which can also be run using the command line using the following:

```
runMapGenerator
```

#### Input Map Size
After running the script or entering the command shown above, the user will be asked for the desired map size. Please enter integers, inputs of type _double_ will be floored. 

```
Size of Map (X): 
Size of Map (Y):
```

#### Input Map Movement Criteria
Next, the user will be asked what map criteria should be used. An input of _1_ indicates that the A* algorithm will only move orthogonally when attempting to find an optimal path, while an input of _2_ indicates that the A* algorithm will move both orthogonally and diagonally when attempting to find an optimal path.

``


At the end of this process, a dialog box will appear allowing the user to determine the location where the map will be save. Each map contains the following components:

* Legend (for obstacles, target, start, and free spaces)
* Criteria (1 for orthogonal movements only, 2 for both orthogonal and diagonal movements)
* Map (contains the obstacles, target, and start locations)

After creating the map and saving the location, the user will be asked if they would like to load the map into the workspace. Enter `y` if you would like to load the map into the workspace.

### Loading Maps into Workspace
Maps can loaded into the workspace by either drag-and-dropping the file into the command window, or using the load() functions. To use the load function, you will need to know the path of the where the map is located. Use the command shown below, replacing \<path\> with the path of the map.

```
load('<path>');
```

### Retrieving Map Contents
The map will be saved as a `.mat` file, and when brought into the workspace, will have the name `map`. The components of the map can be retrieved using by typing the following into the command line:

```
map.legend % display the legend for the map
map.criteria % display the move criteria for the map
map.data % display the obstacle/target/start location(s)
```

### Default Map Legend
If you use the `runMapGenerator` command/run file, the default legend for obstacles/target/start location(s) will be used which is shown below. If you would like to customize the legend, when the question appears asking if you would like to customize the legend, enter `y` when the question appears and set the values for the various legend components.

```
obstacles = -1
target = 0
start = 1
freeSpace = 2
```


## How To Use This Repo

```
astar = AStar_Structure_Fast;
load('<path>');
astar.runMap(map.data,map.criteria);
```

```
astar.displaySolution;
```

```
astar.displayCutCornerPath;
```

```
astar.displayOptimizedSolution;
```

```
astar.removeSolution;
astar.removeCutCornerPath;
astar.removeOptimizedSolution;
```

## Helpful Links

To get a better understanding on how the A* algorithm works, please take a look at the following code on [MATLAB's File Exchange](http://www.mathworks.com/matlabcentral/fileexchange/26248-a---a-star--search-for-path-planning-tutorial "A* Tutorial")

## Troubleshooting

#### Running the files from command line isn't working!
**_Cause_**: The files from this repo are not in your current MATLAB path.  
**_Solutions_**: Update the [MATLAB path](http://www.mathworks.com/help/matlab/ref/addpath.html "How to Add Files to MATLAB Path") to include the files from this repo, or change the current folder to the folder containing the files in this repo (Linux commands can be used in the MATLAB command line in order to change directories)