This page contains detailed instructions on how to create and graph a trajectory.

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