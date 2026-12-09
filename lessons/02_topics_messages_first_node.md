# Lesson 2 - Topics, messages and your first rclpy node

Version 1.0.1 - created 2026-12-09, last modified 2026-12-09
Change history: 1.0.1 one line per paragraph (no hard wraps); content unchanged. 1.0.0 first version.

**Goal:** know what is inside `/cmd_vel` and `/odom`, and write two small Python nodes: one that drives the mock robot in a square, one that reports where the robot is.
**Where:** the VM, with the mock robot from lesson 1 running.
**Time:** about two hours, in two sittings if you like (sections 1-3, then 4-6).

---

## 0. Set up for writing code (once)

From now on you write code, so it's worth making editing comfortable.

**VS Code Remote-SSH (recommended).** VS Code runs on your PC; the files, terminals and ROS live on the VM. No copying files back and forth.
1. In VS Code on the PC, install the extension **Remote - SSH** (by Microsoft).
2. Press F1, choose **Remote-SSH: Connect to Host...**, type `steve@192.168.1.146`, enter your password.
3. A new VS Code window opens, connected to the VM. **File > Open Folder** works on the VM's folders, and **Terminal > New Terminal** gives you a VM shell.

**The lessons repo on the VM** (your exercises go into it):
```bash
git clone git@github.com:stvenmobile/ros2-lessons.git ~/ros2-lessons
```

---

## 1. Messages: what actually travels on a topic

Every topic carries one **message type**, a fixed structure defined in a `.msg` file. You can look any of them up:

```bash
ros2 topic list -t                              # every topic with its type
ros2 interface show geometry_msgs/msg/Twist     # what a Twist contains
```

### `/cmd_vel` - `geometry_msgs/msg/Twist`
```
Vector3 linear     # x, y, z in m/s
Vector3 angular    # x, y, z in rad/s
```
Six numbers. A wheeled robot that can only drive forward/back and turn uses just two:
- `linear.x` - forward speed (m/s, negative = backward)
- `angular.z` - turning speed (rad/s, positive = turn left / anticlockwise seen from above)

The other four (sideways, up, roll, pitch) are ignored by the diff drive controller. A drone would use them all; a mecanum robot like Mecca would also use `linear.y`.

### `/odom` - `nav_msgs/msg/Odometry`
```bash
ros2 interface show nav_msgs/msg/Odometry
```
Bigger, but only four parts matter:
| Field | Meaning on rover1 |
| :--- | :--- |
| `header.frame_id` = `odom` | The fixed starting point the position is measured from |
| `child_frame_id` = `base_footprint` | The robot (the point on the floor under the axle centre) |
| `pose.pose.position` (x, y) | How far the robot has moved from where it started, in metres |
| `pose.pose.orientation` | Which way it faces, as a **quaternion** (x, y, z, w) |
| `twist.twist` | How fast it is moving right now (a Twist, as above) |

**Quaternions** are four numbers that describe any 3D rotation without the problems angles have. For a robot on a flat floor you only need its heading (yaw), and there is a simple formula: `yaw = 2 * atan2(z, w)`. You'll use it in section 5.

### See them live
With the mock robot running (lesson 1, step 4.2), in another terminal:
```bash
ros2 topic echo /odom --once          # one complete message
ros2 topic hz /odom                   # how often it arrives (expect ~50 Hz)
```
Then drive from the command line, no teleop:
```bash
ros2 topic pub -r 10 /cmd_vel geometry_msgs/msg/Twist "{linear: {x: 0.1}, angular: {z: 0.3}}"
```
`-r 10` republishes 10 times a second. The robot drives in a circle; Ctrl-C and it stops within half a second (the `cmd_vel_timeout` from lesson 1). The `{...}` text is the message written in YAML.

---

## 2. What rclpy gives you

Every ROS node written in Python follows the same pattern:

```python
import rclpy                      # the ROS 2 client library for Python
from rclpy.node import Node

class MyNode(Node):               # your node is a class built on rclpy's Node
    def __init__(self):
        super().__init__('my_node')          # the name you'll see in `ros2 node list`
        # here you create publishers, subscribers, timers, parameters

def main():
    rclpy.init()                  # connect to ROS
    node = MyNode()
    rclpy.spin(node)              # hand control to ROS: it calls your callbacks as things happen
    node.destroy_node()
    rclpy.shutdown()
```

The one idea that matters: **your code doesn't run in a loop you write; ROS calls your functions.** You register *callbacks* ("call `tick` every 50 ms", "call `on_odom` whenever an /odom message arrives"), then `spin` waits and calls them. This is called *event-driven* code.

The four things you'll create most often:
| Call | What it does |
| :--- | :--- |
| `self.create_publisher(Twist, 'cmd_vel', 10)` | returns an object with `.publish(msg)` |
| `self.create_subscription(Odometry, 'odom', self.on_odom, 10)` | calls `self.on_odom(msg)` for every message |
| `self.create_timer(0.05, self.tick)` | calls `self.tick()` every 0.05 s |
| `self.declare_parameter('side', 0.5)` | a setting, changeable from the command line |

The `10` is the **queue depth**: how many messages to hold if the receiver falls behind.

---

## 3. A package for your exercises

Code only runs with `ros2 run` if it is in a **package**. Create one for all your exercises, inside the lessons repo, and link it into the workspace like rover1's packages:

```bash
mkdir -p ~/ros2-lessons/exercises && cd ~/ros2-lessons/exercises
ros2 pkg create --build-type ament_python --license MIT \
  --dependencies rclpy geometry_msgs nav_msgs \
  --node-name square_driver rover1_practice
ln -s ~/ros2-lessons/exercises/rover1_practice ~/rover1_ws/src/
```

`ros2 pkg create` made these (open them in VS Code):
| File | What it's for |
| :--- | :--- |
| `package.xml` | The package's name, version and **dependencies** (`rclpy`, `geometry_msgs`, `nav_msgs`) |
| `setup.py` | How to install it. Its `entry_points` maps a command name to a function: `'square_driver = rover1_practice.square_driver:main'` is what makes `ros2 run rover1_practice square_driver` work |
| `rover1_practice/square_driver.py` | Your node (a "Hi from rover1_practice" placeholder for now) |
| `setup.cfg`, `resource/`, `test/` | Boilerplate; leave them alone |

Build it once and try the placeholder:
```bash
cd ~/rover1_ws
colcon build --packages-select rover1_practice --symlink-install
source install/setup.bash
ros2 run rover1_practice square_driver          # prints: Hi from rover1_practice.
```
`--symlink-install` links your `.py` files instead of copying them, so **edits take effect without rebuilding**. You only rebuild when you add a new node (a new `entry_points` line) or change `package.xml`.

---

## 4. Exercise A: drive a square

Replace everything in `rover1_practice/square_driver.py` with this. Read it once top to bottom first; the notes after it explain each part.

```python
"""square_driver.py - drive rover1 around a square by timing, then stop.

Version 1.0.0 - created 2026-12-09, last modified 2026-12-09

  ros2 run rover1_practice square_driver
  ros2 run rover1_practice square_driver --ros-args -p side:=1.0 -p speed:=0.15
"""
import math

import rclpy
from rclpy.node import Node
from geometry_msgs.msg import Twist


class SquareDriver(Node):

    def __init__(self):
        super().__init__('square_driver')

        # (1) parameters, with defaults
        self.declare_parameter('side', 0.5)        # m
        self.declare_parameter('speed', 0.2)       # m/s
        self.declare_parameter('turn_speed', 0.5)  # rad/s
        side = self.get_parameter('side').value
        speed = self.get_parameter('speed').value
        turn_speed = self.get_parameter('turn_speed').value

        # (2) the plan: 4 x (drive one side, turn 90 deg), as (seconds, forward m/s, turn rad/s)
        self.plan = []
        for _ in range(4):
            self.plan.append((side / speed, speed, 0.0))
            self.plan.append(((math.pi / 2) / turn_speed, 0.0, turn_speed))
        self.step = 0
        self.step_start = self.get_clock().now()
        self.done = False

        # (3) a publisher and a timer
        self.pub = self.create_publisher(Twist, 'cmd_vel', 10)
        self.timer = self.create_timer(0.05, self.tick)   # 20 times a second
        self.get_logger().info(f'Square: {side} m sides at {speed} m/s, turns at {turn_speed} rad/s')

    def tick(self):
        # (4) called every 50 ms by ROS
        if self.done:
            return
        if self.step >= len(self.plan):
            self.pub.publish(Twist())          # an all-zero Twist means stop
            self.get_logger().info('Square finished')
            self.done = True
            return

        seconds, forward, turn = self.plan[self.step]
        elapsed = (self.get_clock().now() - self.step_start).nanoseconds / 1e9
        if elapsed >= seconds:
            self.step += 1
            self.step_start = self.get_clock().now()
            return

        msg = Twist()
        msg.linear.x = forward
        msg.angular.z = turn
        self.pub.publish(msg)


def main(args=None):
    rclpy.init(args=args)
    node = SquareDriver()
    try:
        # (5) like rclpy.spin(), but stop once the square is done
        while rclpy.ok() and not node.done:
            rclpy.spin_once(node)
    except KeyboardInterrupt:
        pass                                   # Ctrl-C: the robot stops itself within 0.5 s
    node.destroy_node()
    if rclpy.ok():
        rclpy.shutdown()


if __name__ == '__main__':
    main()
```

**Notes**
1. **Parameters** make the node configurable without editing code: `--ros-args -p side:=1.0`. While it runs, `ros2 param list /square_driver` shows them.
2. **The plan** is just a Python list. Time for a side = distance / speed (0.5 / 0.2 = 2.5 s); time for a 90 deg turn = (pi/2) / turn speed (about 3.1 s).
3. **`'cmd_vel'` without a slash** is a *relative* name. It becomes `/cmd_vel` here, but if the node were started inside a namespace (say `/rover1`), it would become `/rover1/cmd_vel`. Writing names without the slash is the habit that makes multi-robot setups possible later.
4. **Why publish 20 times a second** instead of once per step? The diff drive controller stops the robot if no command arrives for 0.5 s. A node that sends one command and goes quiet would stop the robot almost immediately - a deliberate safety feature (if your node crashes, the robot stops).
5. **`spin_once`** handles one event and returns, so the loop can check `node.done`. `rclpy.spin()` would wait forever.

**Run it** (mock robot running in terminal 1):
```bash
ros2 run rover1_practice square_driver                 # terminal 2
ros2 topic echo /odom --field pose.pose.position       # terminal 3, watch x and y
```
At the end, x and y should be back near 0 (within a few centimetres) and the heading within a few degrees of where it started. The small error comes from the timer: each step can only end on a 50 ms tick.

**Questions to think about while it runs**
- On the real robot, would it come back to 0, 0 as well? (No: wheels slip, the floor isn't perfect, and the timing doesn't know where the robot *actually* is. This is called **open-loop** control: commands go out, nothing comes back. That's the problem Exercise B starts to solve.)
- What happens if you Ctrl-C halfway through? Watch `/odom`: the robot coasts to a stop within half a second, without your node doing anything.

---

## 5. Exercise B: your turn - an odometry watcher

Write a second node, `odom_watcher`, that **subscribes** to `/odom` and logs the robot's x, y and heading in degrees, **once a second** (not 50 times a second).

**Steps**
1. Create `rover1_practice/odom_watcher.py`.
2. Add it to `setup.py`, under `'console_scripts'`, next to the square driver: `'odom_watcher = rover1_practice.odom_watcher:main',`
3. Rebuild once (a new entry point needs it), then `source install/setup.bash`.
4. Run it alongside the square driver.

**Hints**
- Import `Odometry` from `nav_msgs.msg`.
- `self.create_subscription(Odometry, 'odom', self.on_odom, 10)` - in `on_odom(self, msg)`, just save `msg` in `self.latest`.
- A 1-second timer logs `self.latest` (check it isn't `None` yet).
- Heading: `q = msg.pose.pose.orientation`, then `math.degrees(2 * math.atan2(q.z, q.w))`.
- Use `self.get_logger().info(f'x={x:.2f} ...')` to print.

Expected output while the square runs: x climbs to 0.50, the heading jumps by about 90 each turn, and at the end it's near x=0.00, y=0.00.

<details>
<summary>One possible solution (try first!)</summary>

```python
"""odom_watcher.py - log rover1's position and heading once a second.

Version 1.0.0 - created 2026-12-09, last modified 2026-12-09
"""
import math

import rclpy
from rclpy.node import Node
from nav_msgs.msg import Odometry


class OdomWatcher(Node):

    def __init__(self):
        super().__init__('odom_watcher')
        self.latest = None
        self.create_subscription(Odometry, 'odom', self.on_odom, 10)
        self.create_timer(1.0, self.report)

    def on_odom(self, msg):
        self.latest = msg            # keep only the newest; ~50 arrive each second

    def report(self):
        if self.latest is None:
            self.get_logger().info('no /odom yet')
            return
        p = self.latest.pose.pose.position
        q = self.latest.pose.pose.orientation
        heading = math.degrees(2 * math.atan2(q.z, q.w))
        self.get_logger().info(f'x={p.x:.2f} m  y={p.y:.2f} m  heading={heading:.0f} deg')


def main(args=None):
    rclpy.init(args=args)
    node = OdomWatcher()
    try:
        rclpy.spin(node)
    except KeyboardInterrupt:
        pass
    node.destroy_node()
    if rclpy.ok():
        rclpy.shutdown()


if __name__ == '__main__':
    main()
```

The pattern here - a subscriber that stores the latest message, and a timer that acts on it - is one of the most common in ROS. It separates "how often data arrives" from "how often I care".

</details>

**Look at the graph:** with both nodes running, refresh `rqt_graph`. `square_driver` feeds `/cmd_vel`, `/odom` now feeds `odom_watcher`. You have built the outer loop of a robot by hand.

---

## 6. Save your work

```bash
cd ~/ros2-lessons
git add exercises
git commit -m "Lesson 2: square_driver and odom_watcher"
git push
```
Then I can read your code from here, and a `git pull` on the PC shows it there too.

**Optional challenge (C):** make the square **closed-loop**: instead of timing each side, subscribe to `/odom` in the square driver and drive until the distance from the side's starting point reaches `side`; turn until the heading has changed by 90 deg. Watch out for the heading jumping from +180 to -180. If you try it, we'll go through it together.

---

## 7. Check yourself

1. What are the two numbers in a Twist that a differential-drive robot uses?
2. In `/odom`, what are `frame_id` and `child_frame_id`, and what is the position measured *from*?
3. Why does the square driver publish 20 times a second instead of once per step?
4. What does `rclpy.spin()` do, and why does the square driver use `spin_once` in a loop instead?
5. Which file makes `ros2 run rover1_practice square_driver` find your code?
6. When do you need to rebuild with `colcon build`, given `--symlink-install`?
7. Why `'cmd_vel'` rather than `'/cmd_vel'` in `create_publisher`?
8. Why doesn't the timed square come back exactly to the start on the real robot?

<details>
<summary>Answers</summary>

1. `linear.x` (forward speed, m/s) and `angular.z` (turning speed, rad/s).
2. `frame_id` is `odom`, the fixed point where the robot started; `child_frame_id` is `base_footprint`, the robot itself. Position is measured from where the robot was when odometry started.
3. The diff drive controller stops the robot if no `/cmd_vel` arrives for 0.5 s (`cmd_vel_timeout`), so commands must keep coming. It's a safety feature: a crashed node means a stopped robot.
4. `spin()` waits for events forever and calls your callbacks. `spin_once()` handles one event and returns, so the loop can stop when `node.done` is set.
5. `setup.py`, through its `entry_points` / `console_scripts` line (and the package being built and sourced).
6. When you add a new node (a new entry point) or change `package.xml` / `setup.py`. Plain edits to a `.py` file don't need it.
7. A relative name follows the node's namespace, so the same code works for a robot started under `/rover1` or `/robot2`.
8. It is open-loop: it commands speeds for set times and never checks where the robot actually got to. Wheel slip, floor, acceleration and timing errors all add up.

</details>

**Bring back:** your exercise B code (or push it), anything that errored, and the shakiest questions. Next: lesson 3, the URDF and TF frames - where `odom`, `base_footprint` and `laser` come from.
