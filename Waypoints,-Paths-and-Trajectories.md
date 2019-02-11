There are three things at the core of RobotPathfinder. These are waypoints, paths and trajectories.

## Waypoints
A waypoint represents a location on a path which a robot must pass through. It has an X and Y coordinate, as well as a heading (i.e. direction the robot is in). The heading of a waypoint is in *radians* and follows the unit circle. That is, zero is towards the positive X-axis (right), <sup>&pi;</sup>/<sub>2</sub> is towards the positive Y-axis (up), and so on.

In RobotPathfinder, the class `robot.pathfinder.core.Waypoint`, or any class that inherits from it, are considered waypoints. 

## Paths
A path is basically a way to connect two or more points (waypoints). The path alone only specifies what points the robot should pass through in order to get from point A to point B, but no information about things such as where the robot should be for a given point in time.

In RobotPathfinder, any class that inherits from the abstract class `robot.pathfinder.core.path.Path` is considered a path. A path has the following:
* A list of Waypoints the robot passes through
* An *alpha* value. This is the turn smoothness constant. In a nutshell, a smaller value means that the robot can perform more aggressive turns at waypoints, and vice versa.
* A method to get the position of the path for a certain "time" value in the range [0, 1]
* A method to get the derivative of the path for a certain "time" value in the range [0, 1] (as a vector)
* A method to get the second derivative of the path for a certain "time" value in the range [0, 1] (as a vector)

There are many different types of paths available in RobotPathfinder. All of these paths are smooth curves between one or more points. They are:
* The B&#233;zier path
* The Cubic Hermite path
* The Quintic Hermite path

In general, you don't need to worry much about the differences between these path types. Quintic Hermite is the default, and it usually never needs to be changed.

## Trajectories
A trajectory is a more detailed plan for a robot to drive out a path. In addition to having the points the robot should pass through, trajectories also contain information about how the robot should pass through these points. For every single point in time, a trajectory contains information about the whereabouts of the robot, the velocity of the robot, the acceleration of the robot and etc. With this information, one can then use a control loop such as a PID control to accurately follow the path.

In RobotPathfinder, any class that implements the interface `robot.pathfinder.trajectory.Trajectory` is considered a trajectory. Note that because trajectory implementations vary drastically between different types, the `Trajectory` interface only has a few common methods such as getting the heading of the entire robot.