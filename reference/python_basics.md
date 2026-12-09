# Python basics for ROS 2 nodes

Version 1.0.0 - created 2026-12-09, last modified 2026-12-09
Change history: 1.0.0 first version, from the questions asked during lesson 2.

A reference for the Python ideas that every rclpy node leans on: functions, classes, objects, `self`, inheritance, callbacks and message queues. Each section has something you can try in `python3` on the VM (type `exit()` to leave).

---

## 1. Functions

```python
def area(width, height):
    return width * height

area(3, 4)      # 12
```

`def` defines a function and names its **parameters** (`width`, `height`). A function takes inputs, does its work and returns. It remembers nothing between calls: its parameters and any names created inside it are **local** and disappear when it returns.

---

## 2. Classes and objects

A **class** is a blueprint. An **object** (also called an **instance**) is one thing built from it, carrying its own data.

```python
class Battery:
    def __init__(self, cells):
        self.cells = cells
        self.volts = 0.0

    def update(self, volts):
        self.volts = volts

    def per_cell(self):
        return self.volts / self.cells

rover_pack = Battery(3)     # one battery with 3 cells
drone_pack = Battery(4)     # a second, separate battery with 4 cells

rover_pack.update(11.7)
drone_pack.update(15.2)
rover_pack.per_cell()       # 3.9
drone_pack.per_cell()       # 3.8
```

- `class` defines a class. `def` inside a class defines a **method** (a function that belongs to the class).
- Values stored with `self.something` are **attributes**: data that lives on the object for as long as the object exists.
- Think of a cookie cutter: `Battery` is the cutter, each `Battery(...)` call makes a new cookie.

---

## 3. What happens when you write `rover_pack = Battery(3)`

1. **Python makes a new, empty object.** Every object has a small dictionary for its attributes; right now it is empty: `{ }`. The object remembers that it is a Battery.
2. **Python calls `__init__` with that object as `self`**: in effect `Battery.__init__(new_object, 3)`. For the length of this call there are two local names: `self` (the new object) and `cells` (the number 3).
3. **`self.cells = cells`** copies the value of the temporary parameter `cells` into the object's dictionary under the key `cells`. The two `cells` are different things: the right side is the local parameter, the left side is an entry on the object. The names don't have to match (`self.number_of_cells = cells` works too); matching is just a convention. The object is now `{'cells': 3}`.
4. **`self.volts = 0.0`** adds a starting value: `{'cells': 3, 'volts': 0.0}`.
5. **`__init__` ends.** The local names `self` and `cells` disappear, but the object stays. `__init__` returns nothing; it only fills in the object (returning a value from it is an error).
6. **The name `rover_pack` is attached to the finished object.**

`self` during `__init__` is **not** the class `Battery`; it is the new object, the same one that ends up called `rover_pack`. You can prove it:

```python
class Battery:
    def __init__(self, cells):
        print('self is', id(self), '- is it the class?', self is Battery)
        self.cells = cells

rover_pack = Battery(3)
print('rover_pack is', id(rover_pack))      # the same number as self above
vars(rover_pack)                            # {'cells': 3} - the object's dictionary
```

The values you pass when creating an object (the `3` in `Battery(3)`) are really the parameters of `__init__`. The brackets on the `class` line mean something else: `class OdomWatcher(Node):` names the class it **inherits from** (section 7).

---

## 4. `self`

**`self` is the particular object a method is working on.** There is one `per_cell` method, shared by every battery; `self` tells it which battery's data to use.

Python passes it for you. When you write

```python
rover_pack.per_cell()
```

Python calls `Battery.per_cell(rover_pack)`, so inside the method `self` is `rover_pack`. That's why every method's first parameter is `self` but you never pass it yourself.

**Where `self` exists:** only inside a method, while that method runs. It is an ordinary parameter, so it is local to each call. Each method gets its own `self`, all pointing at the same object, and that's how methods share data. Outside the methods (at the top of the file, in `main()`) you use the object's own name instead: `node.latest` from outside is `self.latest` from inside. Lines directly under `class Battery:`, outside any `def`, can't use `self` either: they run once when the class is defined, before any object exists.

**`self` is not a keyword.** It's just the name everyone agrees to use for the first parameter; `def per_cell(me): return me.volts / me.cells` works identically. Always use `self` anyway: everyone reading Python expects it.

---

## 5. Attributes versus local names

```python
def on_odom(self, msg):
    latest = msg          # local name: gone when on_odom returns
    self.latest = msg     # attribute: stays on the object; other methods can read it
```

A plain name inside a method is temporary. `self.` makes it part of the object. In a ROS node, where callbacks run separately (section 8), anything that must survive from one callback to another needs `self.`.

Declare every attribute in `__init__`, even if it starts empty (`self.latest = None`). Then one look at `__init__` tells you everything the object holds, and later code can test `if self.latest is None:`.

---

## 6. Methods: what goes in the parameters

`self` is always the first parameter. Whether a method needs more depends on where its information comes from:

- **Information the object already holds:** read it through `self`; no parameter needed. `per_cell(self)` needs nothing else because `volts` and `cells` are already stored on the object.
- **New information from outside:** pass it in. `update(self, volts)` brings a new reading in and stores it for later.

**Data lives on each object; methods live once, on the class.** `'per_cell' in vars(rover_pack)` is `False`, `'per_cell' in vars(Battery)` is `True`. When you write `rover_pack.per_cell()`, Python looks in the object's dictionary, doesn't find it, looks in the class, finds it, and calls it with `rover_pack` as `self`.

---

## 7. Inheritance: how a node gets its ROS powers

```python
from rclpy.node import Node

class OdomWatcher(Node):
    def __init__(self):
        super().__init__('odom_watcher')
        self.latest = None
        self.create_subscription(Odometry, 'odom', self.on_odom, 10)
        self.create_timer(1.0, self.report)
```

- `class OdomWatcher(Node)` means **an OdomWatcher is a kind of Node**. It **inherits** every method rclpy's `Node` class has: `create_publisher`, `create_subscription`, `create_timer`, `get_logger`, `declare_parameter` and many more. That's why `self.create_timer(...)` works although you never wrote `create_timer`.
- `super().__init__('odom_watcher')` runs **Node's own setup** first: it connects to ROS and gives the node its name. Leave it out and the first `self.create_...` call fails, because the ROS part of the object was never set up.

So `self` in a node is both **your object** (`self.latest`) and **a full ROS node** (`self.create_timer`). One object, two roles. Nothing about `self` is different in ROS; ROS just uses classes a lot.

---

## 8. Callbacks

A **callback** is a function you hand to someone else to call later, when something happens: "call me when the package arrives".

```python
self.create_subscription(Odometry, 'odom', self.on_odom, 10)
self.create_timer(1.0, self.report)
```

**Pass the function, don't call it:** `self.on_odom` (no brackets) means "this function"; `self.on_odom()` would run it immediately and pass its result. A function in Python is an object you can hand around like any value. Handing it over is called **registering** the callback.

Each kind of callback is called with the arguments that fit its event:

| Registered with | rclpy calls it as | Write it as |
| :--- | :--- | :--- |
| `create_subscription` | `on_odom(msg)` | `def on_odom(self, msg):` |
| `create_timer` | `report()` | `def report(self):` |
| `create_service` | `handle(request, response)` | `def handle(self, request, response): ... return response` |

**Who calls them:** after `rclpy.spin(node)`, your code isn't running; rclpy's **executor** is. It loops: wait until something is ready (a message, a due timer), then call its callback. You don't write the loop; ROS calls your functions.

**Keep callbacks short.** The default executor runs one callback at a time, to the end. A callback that takes 2 seconds blocks every other timer and subscription for 2 seconds, and `time.sleep()` inside a callback freezes the whole node. For step-by-step behaviour, use a timer that checks the clock on each tick (the square driver in lesson 2 does this) instead of sleeping. (Multi-threaded executors and callback groups exist for nodes that really need slow work.)

**Callbacks share information through `self`:** they never call each other; one stores (`self.latest = msg`), another reads later (`self.latest.pose...`). Subscribers keep the latest state up to date; timers act on it. Most ROS nodes are built this way.

---

## 9. Message queues

```python
self.create_subscription(Odometry, 'odom', self.on_odom, 10)
```

The `10` is the **queue depth**, not "every tenth message". The callback runs for **every** message; the depth is how many messages ROS will hold if the callback falls behind. It is shorthand for the subscription's **QoS** (quality of service) settings; publishers have the same number.

The queue is **first in, first out**:

- new messages join at the **back**;
- the callback takes them from the **front**, oldest first;
- when the queue is full, the **oldest** is thrown away to make room.

So with depth 10 and a slow callback you always hold the 10 most recent messages, processed in the order they arrived - which means acting on data that may already be stale. When only "now" matters (odometry, sensor readings), use depth 1, or store the latest and act on a timer (callbacks so fast the queue never fills). A deeper queue is for streams where every message must be handled, such as commands.

---

## 10. Object identity: `id`, `is` and `==`

- `id(obj)` is the object's unique number while it exists - in standard Python, its memory address. It changes every run and means nothing beyond "which object is this".
- `a is b` asks "are these the very same object?" (same id).
- `a == b` asks "are these equal?". Built-in types compare by content (`[1, 2] == [1, 2]` is `True`). Your own classes compare by identity unless you write an `__eq__` method, so two separate `Battery(3)` objects are neither `is` nor `==` each other.

```python
a = Battery(3)
b = Battery(3)      # a second battery with 3 cells
a is b              # False: two objects
c = a               # NOT a copy: a second name for the same object
c is a              # True
c.cells = 4
a.cells             # 4 - same object
```

---

## 11. Errors you will meet

| Error | Usual cause |
| :--- | :--- |
| `TypeError: OdomWatcher.report() takes 0 positional arguments but 1 was given` | `def report():` without `self`. Python passed the object anyway and there was nowhere to put it. |
| `NameError: name 'latest' is not defined`, or a value that "disappears" | `latest` where you meant `self.latest`. |
| `AttributeError: 'NoneType' object has no attribute 'pose'` | Using `self.latest` before the first message arrived; check `if self.latest is None:` first. |
| `AttributeError: 'OdomWatcher' object has no attribute 'create_timer'` (or similar) | Forgot `super().__init__('name')`, or forgot `(Node)` on the class line. |
| The node does nothing, or a callback runs at a strange moment | Passed `self.tick()` (called it) instead of `self.tick` (handed it over). |

---

## Check yourself

1. In `rover_pack = Battery(3)`, what is `self` during `__init__`, and what is `cells`?
2. In `self.cells = cells`, what is each `cells`?
3. Why does `per_cell(self)` need no voltage parameter?
4. Is `self` a Python keyword?
5. What does `class OdomWatcher(Node):` give your node, and what does `super().__init__('odom_watcher')` do?
6. What's the difference between `self.on_odom` and `self.on_odom()`?
7. What does the `10` in `create_subscription(..., 10)` mean?
8. A full queue receives a new message. Which message is dropped, and which is handled next?
9. After `c = a`, how many Battery objects are there?

<details>
<summary>Answers</summary>

1. `self` is the new Battery object being built (the one that becomes `rover_pack`), not the class; `cells` is 3.
2. The right one is the local parameter (gone when `__init__` ends); the left one is an attribute stored on the object.
3. Because the voltage is already stored on the object (`self.volts`, set by `update`); it reads it through `self`.
4. No. It's a conventional name for a method's first parameter.
5. All of rclpy's Node methods (`create_publisher`, `create_timer`, `get_logger`, ...); `super().__init__` runs Node's own setup, connecting to ROS and naming the node.
6. `self.on_odom` hands the function over to be called later; `self.on_odom()` calls it now.
7. The queue depth: how many messages to hold if the callback falls behind. The callback still runs for every message.
8. The oldest is dropped; the oldest remaining is handled next (first in, first out).
9. One. `c` is a second name for the same object.

</details>
