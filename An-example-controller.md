The [_examples_](https://github.com/ARoefer/giskard-language/tree/master/examples) folder contains a proposal for the file structure of a controller. The example is supposed to illustrate how the modular structure of the language is supposed to work. 

## Controller structure
The controller implemented in the example aligns the right gripper of the PR2 robot with a 6-DOF goal. There are two implementations of the controller in the folder. 

The file [_cart\_goal.giskard_](https://github.com/ARoefer/giskard-language/blob/master/examples/cart_goal.giskard) contains all functions needed for the controller and is more like the current controller structure.
[_cart\_goal\_distributed.giskard_](https://github.com/ARoefer/giskard-language/blob/master/examples/cart_goal_distributed.giskard) contains only the the module that is used as the final controller. The other modules and constants used by the controller are imported from the other files:
* [_basicGoals.giskard_](https://github.com/ARoefer/giskard-language/blob/master/examples/basicGoals.giskard) contains a number of modules which are implementing very simple geometrical goals. The modules in this file show how the simplest goals are combined to form more elaborate goals.
* [_pr2.giskard_](https://github.com/ARoefer/giskard-language/blob/master/examples/pr2.giskard) contains a description of the pr2 in the form of the _robot\_pr2_ module. This module declares a number of inputs which model the robot's joint positions. It declares a couple of output fields, which abstract from the specifics of the robot. The list-outputs _controllableConstraints_ and _hardConstraints_ declare the controllable- and hard constraints of the robot. The frame-outputs _elbow\_l_, _elbow\_r_, _ee\_l_ and _ee\_r_ expose the frames of the robot's endeffectors and elbows.
* [_math.giskard_](https://github.com/ARoefer/giskard-language/blob/master/examples/math.giskard) declares mathematical constants and simple, common mathematical functions. At the moment it only declares the unit vectors of three dimensional space.

## Syntax