There are two things at the core of RobotPathfinder. These are paths and trajectories.

### Paths
A path is basically a way to connect two or more points (waypoints). The path alone only specifies what points the robot should pass through in order to get from point A to point B, but no information about things such as where the robot should be for a given point in time.

In RobotPathfinder, any class that inherits from the abstract class `robot.pathfinder.core.path.Path` is considered a path. A path has the following:
* A list of Waypoints

### Trajectories
A trajectory is a more detailed plan for a robot to drive out a path. In addition to having the points the robot should pass through, trajectories also contain information about how the robot should pass through these points. For every single point in time, a trajectory contains information about the whereabouts of the robot, the velocity of the robot, the acceleration of the robot and etc. With this information, one can then use a control loop such as a PID control to accurately follow the path.