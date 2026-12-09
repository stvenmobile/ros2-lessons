# Lesson 1 - How rover1 starts up

Version 1.0.2 - created 2026-12-08, last modified 2026-12-09
Change history: 1.0.2 one line per paragraph (no hard wraps); content unchanged. 1.0.1 section 4.1: real clone address (was a placeholder), ros-dev-tools for colcon, sourcing explained. 1.0.0 first version (includes a note on where rclpy fits).

**Goal:** understand what happens, step by step, when you type `ros2 launch rover1_bringup rover1.launch.py`, and be able to see each piece running.
**File studied:** `ros2/src/rover1_bringup/launch/rover1.launch.py`
**Where:** the Ubuntu 22.04 / Humble VM. No robot needed.
**Time:** about an hour.

---

## 1. Five words first

| Word | What it means in ROS 2 | rover1 example |
| :--- | :--- | :--- |
| **Node** | One running program that does one job. | `robot_state_publisher` |
| **Topic** | A named channel that nodes send messages on. Anyone can publish, anyone can listen; they don't know about each other. | `/cmd_vel`, `/odom` |
| **Message** | A typed piece of data sent on a topic. | `geometry_msgs/Twist` (a speed) |
| **Parameter** | A setting a node reads, by name. | `wheel_radius: 0.0411` |
| **Package** | A folder of code, config and launch files that gets built and installed together. | `rover1_bringup` |

A **launch file** is a script that starts several nodes at once, with their parameters, so you don't need eight terminals.

**Where rclpy fits.** A node is just a program that uses a ROS 2 *client library* to talk to the rest of the system: create publishers and subscribers, read parameters, run timers. **rclpy** is that library for Python, and **rclcpp** is the same thing for C++. They offer the same ideas with different syntax. Every node in this lesson already exists: `robot_state_publisher` and the controller manager are C++ (rclcpp) programs from standard packages, and the launch file itself is Python but uses the `launch` libraries, not rclpy. In lesson 2 you write your own node with rclpy.

---

## 2. The one idea that makes launch files confusing

A launch file **does not run anything itself**. Its job is to return a *description*: a list of "start this node with these settings", "declare this argument", "when X finishes, start Y". `ros2 launch` then carries the description out.

That's why you see things like `LaunchConfiguration('device')` instead of plain strings. It's a *placeholder* ("whatever the `device` argument turns out to be"), filled in when the launch runs. If you added `print(device)` to the file, you'd see an object, not `/dev/rover1_llc`. These placeholders are called **substitutions**.

---

## 3. Reading the file, top to bottom

### Imports (lines 10-17)
Everything comes from two libraries: `launch` (general: arguments, conditions, events) and `launch_ros` (ROS-specific: `Node`, finding package folders). Nothing to learn here except where things come from.

### `generate_launch_description()`
`ros2 launch` looks for exactly this function name and calls it. Everything else is inside it.

### The three arguments
```python
use_mock_hardware = LaunchConfiguration('use_mock_hardware')
device = LaunchConfiguration('device')
teleop = LaunchConfiguration('teleop')
```
Placeholders for the three settings you can pass on the command line, like `use_mock_hardware:=true`. They are *declared* (with defaults and help text) at the bottom of the file with `DeclareLaunchArgument`. Run `ros2 launch rover1_bringup rover1.launch.py --show-args` to see them.

### The robot description
```python
robot_description = {'robot_description': ParameterValue(Command(['xacro ', ...urdf.xacro, ' use_mock_hardware:=', ...]), value_type=str)}
```
- The robot's shape is in `urdf/rover1.urdf.xacro`. **Xacro** is URDF with variables and `if`s.
- `Command([...])` runs the `xacro` program at launch time, which turns the `.xacro` file into plain URDF XML.
- The result becomes one long string parameter called `robot_description`. Two nodes get it: `robot_state_publisher` (to know the shape) and the controller manager (to know the hardware).
- Notice that `use_mock_hardware` and `device` are passed *into* xacro. Inside the URDF, the `<ros2_control>` block uses them to pick the hardware: `mock_components/GenericSystem` (a fake that just pretends) or `rover1_hardware/Rover1System` (your C++ plugin that talks to the ESP32).

### Node 1: `robot_state_publisher`
Reads the URDF and publishes the robot's fixed geometry as **TF frames** (where the lidar is relative to the body, and so on). It also listens to `/joint_states` to place the wheels. Lesson 3 covers TF.

### Node 2: `control_node` (the controller manager)
```python
Node(package='controller_manager', executable='ros2_control_node',
     parameters=[robot_description, controllers],
     remappings=[('/diff_drive_controller/cmd_vel_unstamped', '/cmd_vel'),
                 ('/diff_drive_controller/odom', '/odom')])
```
- This is the **ros2_control** framework's host program. It loads the hardware plugin named in the URDF and runs a loop at `update_rate: 50` Hz (from `config/rover1_controllers.yaml`): read the hardware, run the controllers, write to the hardware.
- **Remappings** rename topics. The diff drive controller naturally listens on `/diff_drive_controller/cmd_vel_unstamped`. The remapping makes it `/cmd_vel`, the name every teleop tool uses. Likewise its odometry comes out as plain `/odom`.

### Nodes 3 and 4: the spawners
```python
Node(package='controller_manager', executable='spawner', arguments=['joint_state_broadcaster', ...])
Node(package='controller_manager', executable='spawner', arguments=['diff_drive_controller', ...])
```
- A **spawner** is a short-lived helper. It asks the controller manager to load, configure and start one controller, then **exits**. Don't expect to see the spawners in `ros2 node list` later.
- **joint_state_broadcaster** reads the wheel positions and speeds from the hardware and publishes them on `/joint_states`.
- **diff_drive_controller** turns a body speed (`/cmd_vel`: forward m/s, turn rad/s) into two wheel speeds, and turns the measured wheel motion back into odometry (`/odom`, and the TF `odom -> base_footprint`).

### The ordering trick
```python
RegisterEventHandler(OnProcessExit(target_action=joint_state_broadcaster, on_exit=[diff_drive]))
```
"When the joint_state_broadcaster spawner *exits* (meaning it's done), start the diff_drive spawner." Without this, everything in the list starts at once, in no guaranteed order. Starting the controllers one after another avoids start-up races.

### Optional gamepad teleop
`IncludeLaunchDescription(...teleop_joy.launch.py, condition=IfCondition(PythonExpression(["'", teleop, "' == 'joy'"])))`: include another launch file, but only if `teleop:=joy` was given. `PythonExpression` builds the test `'joy' == 'joy'` at launch time (another substitution).

### The return
The final `LaunchDescription([...])` is the description itself: three argument declarations and five actions.

---

## 4. Hands-on: watch it run (VM)

### 4.1 Get the packages onto the VM (once)
```bash
sudo apt install ros-dev-tools ros-humble-ros2-control ros-humble-ros2-controllers ros-humble-xacro \
  ros-humble-robot-state-publisher ros-humble-teleop-twist-keyboard ros-humble-rqt-graph
git clone git@github.com:stvenmobile/rover1.git ~/rover1     # the repo lives outside the workspace
mkdir -p ~/rover1_ws/src && cd ~/rover1_ws/src
ln -s ~/rover1/ros2/src/rover1_bringup ~/rover1/ros2/src/rover1_hardware .
source /opt/ros/humble/setup.bash
cd ~/rover1_ws && colcon build --packages-select rover1_hardware rover1_bringup
source install/setup.bash
```
- `ros-dev-tools` brings `colcon` (the build tool) and `rosdep`.
- The workspace's `src/` holds only links to the two packages, so colcon builds exactly those (with the whole repo inside `src/`, it would also pick up `rover1_web`).
- The build ends with `Summary: 2 packages finished`. Always run `colcon build` from the workspace folder (`~/rover1_ws`), never from inside `src/`.
- **Every new terminal needs both `source` lines**: the first adds ROS itself, the second adds your workspace's packages. Add the first to `~/.bashrc` once: `echo "source /opt/ros/humble/setup.bash" >> ~/.bashrc`

### 4.2 Launch with mock hardware (terminal 1)
```bash
ros2 launch rover1_bringup rover1.launch.py use_mock_hardware:=true
```
Read the log as it scrolls. You should be able to spot each step from section 3: the robot description loading, the hardware (`GenericSystem`), and each controller being loaded and activated.

### 4.3 Look around (terminal 2, after `source ~/rover1_ws/install/setup.bash`)
```bash
ros2 node list                    # which nodes are alive? (where did the spawners go?)
ros2 control list_controllers     # both controllers 'active'?
ros2 topic list                   # find /cmd_vel and /odom
ros2 topic info /cmd_vel -v       # who subscribes to it?
rqt_graph                         # the picture of nodes and topics
```
In `rqt_graph`, compare what you see with the diagram from our conversation. Because of the remapping, the controller's subscription shows up as `/cmd_vel`.

### 4.4 Drive the mock robot
Terminal 2:
```bash
ros2 run teleop_twist_keyboard teleop_twist_keyboard
```
Terminal 3:
```bash
ros2 topic echo /odom --field pose.pose.position
```
Press `i` (forward) a few times in terminal 2 and watch `x` grow in terminal 3. The mock hardware has `calculate_dynamics: true`, so it integrates the wheel speeds and the odometry really moves.

### 4.5 Try the arguments
Stop the launch (Ctrl-C) and try:
```bash
ros2 launch rover1_bringup rover1.launch.py --show-args
ros2 launch rover1_bringup rover1.launch.py                    # no robot here: what error appears?
```
The second one tries to open `/dev/rover1_llc` through your real plugin, and fails after its 5-second start-up timeout because nothing is there. Reading that error is part of the lesson: it shows the `use_mock_hardware` switch really chose a different plugin.

### 4.6 Bonus: the fake ESP32
```bash
python3 ~/rover1/ros2/tools/fake_llc.py /tmp/rover1_fake      # terminal 1
ros2 launch rover1_bringup rover1.launch.py device:=/tmp/rover1_fake        # terminal 2
```
Now your real C++ plugin is running and talking serial to a Python program pretending to be the ESP32. Drive it as in 4.4. Lesson 5 opens up what passes between them.

---

## 5. Check yourself

Answer out loud or in a note before opening the answers.

1. Does a launch file start nodes itself?
2. Why is `device` a `LaunchConfiguration` instead of a plain string?
3. Which two nodes receive `robot_description`, and why does each need it?
4. Why don't the spawners appear in `ros2 node list`?
5. What does the remapping on `control_node` change, and why is it there?
6. What would go wrong without the `OnProcessExit` handler?
7. Which node turns `/cmd_vel` into wheel speeds?
8. With `use_mock_hardware:=true`, is `rover1_system.cpp` running?

<details>
<summary>Answers</summary>

1. No. It returns a description; `ros2 launch` carries it out.
2. Its value isn't known when the file is read; it is filled in at launch time from the command line or the default.
3. `robot_state_publisher` (to publish the robot's geometry as TF) and the controller manager (to read the `<ros2_control>` block and load the right hardware plugin and joints).
4. Each one loads and starts one controller, then exits.
5. It renames the controller's topics to the standard `/cmd_vel` and `/odom`, so ordinary teleop tools, SLAM and Nav2 find them without extra setup.
6. Both spawners would start together, in no guaranteed order; the drive controller might start before the joint state broadcaster.
7. `diff_drive_controller`, running inside the controller manager.
8. No. The URDF's `xacro:if` swaps in `mock_components/GenericSystem` instead.

</details>

**Bring back:** anything in the launch log you couldn't place, your `rqt_graph` screenshot if it didn't match the diagram, and whatever question 1-8 felt shaky. Next: lesson 2, topics and messages, and your first Python node.
