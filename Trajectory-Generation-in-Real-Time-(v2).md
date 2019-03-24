RobotPathfinder is capable of generating trajectories in real time, even on slower processors like the NI roboRIO. This page outlines some tips.

## Real Time Trajectory Generation
As RobotPathfinder is written entirely in Java, performance isn't the best. However, real-time trajectory generation is still possible, if the segment count has been reduced and the JIT has done its work. 

The first time a trajectory is generated with RobotPathfinder, Java executes its bytecode directly. This leads to slower generation speeds. However, when trajectory generation is done multiple times, Java will detect that RobotPathfinder contains a performance hot spot, and the JIT (Just-In-Time compiler) will try to compile RobotPathfinder's bytecode into machine code, leading to performance increases of up to 100x. For this reason, when the robot first starts up, you can generate a bunch of random trajectories in order to invoke the JIT:
```java
    /**
     * This static method makes RobotPathfinder generate a bunch of random trajectories in an attempt to
     * activate the JIT and improve performance. 
     * @param count The number of random trajectories to generate
     * @return The final time it takes to generate a trajectory
     */
    public static long warmupRobotPathfinder(int count) {
        for(int i = 0; i < count; i ++) {
            long start = System.currentTimeMillis();
            TrajectoryParams params = new TrajectoryParams();
            params.alpha = Math.random() * 200;
            params.isTank = true;
            params.pathType = PathType.QUINTIC_HERMITE;
            params.segmentCount = 500;
            params.waypoints = new Waypoint[] {
                new Waypoint(0, 0, Math.PI / 2),
                new Waypoint(Math.random() * 100, Math.random() * 100, Math.PI * 2 * Math.random()),
            };
            @SuppressWarnings("unused")
            TankDriveTrajectory trajectory = new TankDriveTrajectory(RobotMap.specs, params);
            if(i == count - 1) {
                return System.currentTimeMillis() - start;
            }
        }
        System.gc();
        return -1;
    }
```

Additionally, the generation time increases directly as the number of segments increase. Therefore, it is recommended that a segment count in the range of 100-500 be used for real-time trajectory generation (the default is 1000).