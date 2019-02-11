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

## Generating Trajectories
In order to generate a trajectory, we have to specify key information such as the waypoints and the specifications of the robot (maximum velocity, acceleration, etc.). In RobotPathfinder, robot specifications are stored in the class `robot.pathfinder.core.RobotSpecs`. So first we create a `RobotSpecs` object:
```java
// Constructor takes the robot's maximum velocity, acceleration and optionally base plate width (distance between opposite wheels).
RobotSpecs specs = new RobotSpecs(45, 53, 23);
```
Note that you can use any units you want here, as long as they're consistent everywhere. For example, if you used units of inches for distance and seconds for time, both the robot specs and the waypoints have to be specified in inches, and times have to be provided in seconds, and so on.

Now, we specify the various other parameters for our trajectory, as well as the waypoints, in a `robot.pathfinder.core.TrajectoryParams` object:
```java
TrajectoryParams params = new TrajectoryParams();
// Specify the waypoints
params.waypoints = new Waypoint[] {
    // List every single one of the waypoints in order
    // You can use more than 2 waypoints if necessary
    new Waypoint(0.0, 0.0, Math.PI / 2),
    new Waypoint(60.0, 120.0, Math.PI / 2),
};
// The turn smoothness constant
params.alpha = 150.0;
// The number of segments used in generation
params.segmentCount = 500;
// Must be set to true for tank drive trajectories
params.isTank = true;
// Quintic Hermite is usually the best option
params.pathType = PathType.QUINTIC_HERMITE;
```
As mentioned before, `TrajectoryParams.alpha` is the turn smoothness constant. It basically specifies how tight the turns are at the waypoints. The larger the value, the bigger the turns the robot needs to make at the waypoints. `TrajectoryParams.segmentCount` specifies the number of segments used in the generation. A higher value means that the trajectory will be more accurate and closer to perfect, but also increases the time required for generation and RAM usage.

Finally, pass the `RobotSpecs` and `TrajectoryParams` into the constructor and create a new `robot.pathfinder.trajectory.TankDriveTrajectory`:
```java
TankDriveTrajectory trajectory = new TankDriveTrajectory(specs, params);
```