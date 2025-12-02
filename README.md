# ECE 3641 Lab 5 - ROS Publisher and Subscriber

**Name:** Hadi Ayyad  
**Date:** December 1, 2025

## Summary

This lab demonstrates basic ROS communication using publisher-subscriber pattern with ROS Melodic on Ubuntu 18.04.

Two Python nodes were created:
- **talker.py**: Publishes "hello world" messages to the 'chatter' topic at 10Hz
- **listener.py**: Subscribes to 'chatter' topic and displays received messages

## Environment
- Ubuntu 18.04 LTS
- ROS Melodic
- Package: hadi
- Workspace: ~/ece3641-2025-03/catkin_ws

## Running the Nodes

Terminal 1:
```bash
roscore
```

Terminal 2:
```bash
rosrun hadi talker.py
```

Terminal 3:
```bash
rosrun hadi listener.py
```

## Demo Video

[YouTube Demo](https://www.youtube.com/watch?v=-XhWeY3NEXU)
