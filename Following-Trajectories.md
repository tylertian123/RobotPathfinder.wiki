Now that you have a trajectory generated, this page describes how to follow these trajectories with a real robot to achieve optimal results.

## Followers
Generating the trajectory is only half the work. The trajectory contains information about the position, velocity and acceleration of the robot at any given time. So in order to actually drive out a trajectory in real life, we have to somehow make the motors turn an exact amount, at an exact speed and acceleration at any given time. However, most motors and motor controllers are not this simple. It's not as easy as just telling the motor controller to spin the motor at some speed; most of the time you're only able to control the percentage output and direction of the motor. 

Fortunately, RobotPathfinder comes with an easy solution to this problem - followers. A follower will take a trajectory, and use the magic of *PIDs* to control the motors so that they follow the trajectory as best as they can. (If you're not familiar with PIDs, you can learn the basics [here](https://youtu.be/UR0hOmjaHp0).) RobotPathfinder's followers use PDVA controllers (more on that later).

### PDVA Control
Instead of using the more common PID control, RobotPathfinder uses the PDVA controller instead. The P and D terms still stand for proportional and derivative. The V and A terms are velocity and acceleration *feedforward* terms. Basically, they take the desired velocity and acceleration for that moment in time and multiplies them by a constant, then adds it to the total output. Finally, there is an optional Directional-Proportional term. This term takes the difference between the direction the robot is supposed to be facing and the actual direction the robot is facing and multiplies it by a constant, then adds it to the total output. 

### Using Followers
All followers inherit from the abstract class `robot.pathfinder.follower.Follower`. Currently, RobotPathfinder only provides one follower, the `robot.pathfinder.follower.TankFollower`, which takes a `TankDriveTrajectory` and follows it.

Before creating the `TankFollower` object, we first have to specify several methods for the follower to set the motor outputs, get distance feedback from the encoders attached to the motors, get times, and so on:
* `robot.pathfinder.follower.Follower.Motor` is a functional interface that sets a motor's output. There is a single method `set(double)`, with 0 being neutral (not moving), 1 being full speed forwards and -1 being full speed backwards.
* `robot.pathfinder.follower.DistanceSource` is a functional interface that provides distance feedback. It has a single method `getDistance()`, which should return the distance a wheel has travelled. The units must be the same as the units used in the trajectory generation.
* `robot.pathfinder.follower.TimestampSource` is a functional interface that provides time information. There is a single method `getTimestamp()`, which should return time in **seconds**. 
* `robot.pathfinder.follower.DirectionSource` is a functional interface that provides direction (heading) information. There is a single method `getDirection()`, which should return the direction the robot is facing in **radians**, with counterclockwise turns being positive. This is optional and is only used if you want to use the Directional-Proportional feedback.

The following example is on an FRC robot:
```java
public static final Motor L_MOTOR = Robot.drivetrain::setLeftMotor;
public static final Motor R_MOTOR = Robot.drivetrain::setRightMotor;
public static final DirectionSource GYRO = () -> {
    return Math.toRadians(Robot.drivetrain.getHeading());
};
public static final DistanceSource L_DISTANCE_SOURCE = Robot.drivetrain::getLeftDistance;
public static final DistanceSource R_DISTANCE_SOURCE = Robot.drivetrain::getRightDistance;
public static final TimestampSource TIMESTAMP_SOURCE = Timer::getFPGATimestamp;
```

Now, we create a follower by passing in the methods, and the PDVA constants:
```java
TankFollower follower = new TankFollower(trajectory, L_MOTOR, R_MOTOR, L_DISTANCE_SOURCE, R_DISTANCE_SOURCE, TIMESTAMP_SOURCE, 
        GYRO, kV, kA, kP, kD, kDP);
```

Before we start the control loop, the follower needs to be initialized to signal the start of a control loop:
```java
follower.initialize();
```

Finally, we run the follower in a loop, until the trajectory finishes:
```java
while(follower.isRunning()) {
    follower.run();
    try {
        Thread.sleep(5);
    }
    catch(InterruptedException e) {
        e.printStackTrace();
    }
}
```
Note that if the follower is interrupted before it could finish, the method `robot.pathfinder.follower.TankFollower.stop()` must be called to stop the following.

### Tuning PDVA Constants
Tuning a control system can be a real pain. Fortunately, here are a few tips to get you started:
* Start with the velocity feedforward term. Getting the value for this term is easy; just set it to be 1.0 divided by the maximum velocity of the wheels. (This is so that when the velocity is at the maximum, the motors also get set to the maximum output.)
* Use the acceleration feedforward term and the proportional feedback term to lower the remaining error.
* Adjust the derivative term as needed.