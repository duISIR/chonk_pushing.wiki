# Robot Localization

Fuse robot odometry with Vicon data

Filtered state topic: /odometry/filtered (State feedback of the robot after fusion, use in the MPC loop)

ToDo:
- robot odometry yaw estimation correction (divide with 6.05 or something), create a new topic
- tune weight matrix to have accurate and smooth output
- rviz jumping (must be rviz problem - Jiayi's opinion)
- Simulation check of complete software stack. 
