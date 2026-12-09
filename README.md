# ros2-lessons

Version 1.2.0 - created 2026-12-08, last modified 2026-12-09
Change history: 1.2.0 reference section, Python basics primer. 1.1.1 one line per paragraph (no hard wraps). 1.1.0 lesson 2, `exercises/` folder. 1.0.0 first version, lesson 1.

Lessons for understanding ROS 2 (Humble) through a real robot: **rover1**, a differential-drive robot with a Jetson Orin Nano, an ESP32 motor controller and an RPLidar A1. Each lesson takes one part of rover1's existing, working code, explains it, and ends with hands-on steps and self-check questions.

The aim is to understand clearly how the pieces fit together and how the basic programs work, not to become a ROS expert.

## Starting point

- Knows: topics, publishers, subscribers, services (from online courses); basic Python.
- Weaker: controllers and ros2_control; C/C++ (C++ code is read for what it does, not line by line).
- Practice machine: an Ubuntu 22.04 VM with ROS 2 Humble (also the RViz host). Most lessons need no robot: rover1 runs with mock hardware or a simulated ESP32 (`ros2/tools/fake_llc.py`).

## Lessons

| # | Lesson | rover1 files | Status |
| :--- | :--- | :--- | :--- |
| 1 | [How rover1 starts up](lessons/01_how_rover1_starts_up.md) | `rover1_bringup/launch/rover1.launch.py` | done |
| 2 | [Topics, messages and a first rclpy node](lessons/02_topics_messages_first_node.md) | `/cmd_vel`, `/odom` | ready |
| 3 | The URDF and TF frames | `rover1_bringup/urdf/rover1.urdf.xacro` | planned |
| 4 | ros2_control: controllers, hardware, controller manager | `rover1_bringup/config/rover1_controllers.yaml` | planned |
| 5 | The hardware plugin and the serial protocol | `rover1_hardware/src/rover1_system.cpp`, `fake_llc.py` | planned |
| 6 | SLAM with slam_toolbox | `ros2/SLAM.md` | planned |
| 7 | Navigation with Nav2 | (new) | planned |

## Reference

- [Python basics for ROS 2 nodes](reference/python_basics.md): functions, classes and objects, `self`, inheritance, callbacks, message queues, `id` / `is` / `==`, common errors.

## Exercises

Your own code lives in `exercises/`, starting with the `rover1_practice` package (lesson 2). It is linked into the VM's workspace (`~/rover1_ws/src`), so it builds alongside rover1's packages.

## How a lesson is used

1. Read the lesson next to a terminal on the VM.
2. Do the hands-on section.
3. Answer the "Check yourself" questions before opening the answers.
4. Bring back what didn't make sense; the next lesson starts from there.

Lessons are versioned (version block at the top of each file). The format is plain markdown so the same material can later be used by the Piper assistant for spoken review questions.
