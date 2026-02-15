# **Autonomous Sequence Builder (AutoSequence)**
*A fluent API for building clean, readable, and powerful autonomous routines.*

The `AutoSequence` class provides a mentor‑designed framework for constructing autonomous routines using a simple, chainable API. Students can focus on *what the robot should do*, while the underlying system handles command construction, sequencing, and parallel behaviors.

This page explains how the system works, how to use it, and how to extend it.

---

## **📌 Overview**
`AutoSequence` is a builder-style class that lets you write autonomous routines like this:

```java
return new AutoSequence(record, maxSpeed, maxAngularSpeed)
    .moveTo(Nodes.Hub.RIGHT)
    .intakeDeploy()
    .moveTo(Nodes.Hub.LEFT)
    .intakeRetract()
    .moveTo(Nodes.Hub.CENTER)
    .shoot()
    .build();
```

Each method adds a step to an internal list. When `build()` is called, all steps are assembled into a single WPILib `Commands.sequence(...)`.

---

# **Core Concepts**

### **Sequential Execution**
Every call to an action method adds a `Command` to the `steps` list.  
When `build()` is called, the robot executes them in order.

```
moveTo → intakeDeploy → moveTo → shoot → build()
```

### **Parallel Execution**
Some actions can run *at the same time* using:

- `parallel(...)` — all commands run until *all* finish  
- `race(...)` — all commands run until *one* finishes  
- `deadline(...)` — one command controls when the group ends

These are built using small “sub‑AutoSequences” that isolate each parallel branch.

---

# **Creating an Auto**

Autos are typically defined in a static `build()` method:

```java
public static Command build(SubsystemsRecord record, double maxSpeed, double maxAngularSpeed) {
    return new AutoSequence(record, maxSpeed, maxAngularSpeed)
        .moveTo(...)
        .intakeDeploy()
        .shoot()
        .build();
}
```

The `SubsystemsRecord` gives access to all robot subsystems.

---

# **Movement Commands**

### **moveTo(Pose2d target)**  
Drives the robot to a target pose using the drivetrain.

```java
.moveTo(new Pose2d(5.0, 2.0, Rotation2d.fromDegrees(90)))
```

Movement speed is determined by:

- default `MaxSpeed` and `MaxAngularRate`, or  
- temporary overrides (see below)

---

# **Speed Overrides**

### **withSpeed(speed)**  
Override translational speed for the *next* movement command.

### **withSpeed(speed, angularRate)**  
Override both translational and rotational speed.

### **creep() / slow()**  
Convenience presets for fine control.

Overrides apply **only to the next `moveTo()`** and then reset.

Example:

```java
.withSpeed(1.5)
.moveTo(targetA)   // uses override
.moveTo(targetB)   // uses default speed
```

---

# **Mechanism Actions**
These methods add subsystem-specific commands:

- `intakeDeploy()`
- `intakeRetract()`
- `shoot()`
- `hopperExtend()`
- `waitSeconds(t)`

Each one adds one or more WPILib commands to the sequence.

---

# **Parallel Actions**

Parallel groups allow multiple behaviors to run at once.

---

## **parallel()**
Runs all commands **simultaneously**.  
The group ends when **all** commands finish.

```
[ drive ] ────────────────┐
                          ├── parallel → ends when both finish
[ intake ] ────────┘
```

Example:

```java
.parallel(
    seq -> seq.moveTo(target),
    seq -> seq.intakeDeploy()
)
```

---

## **race()**
Runs all commands in parallel.  
The group ends when **any one** command finishes.  
All others are interrupted.

```
[ drive until note detected ] ──┐
                                ├── race → ends when *either* finishes
[ intake roller ] ──────────────┘
```

Example:

```java
.race(
    seq -> seq.moveTo(target),
    seq -> seq.intakeDeploy()
)
```

---

## **deadline()**
One command is the “deadline.”  
The group ends when **the deadline command finishes**, interrupting the others.

```
[ drive to target ]  ← deadline
[ intake ] ───────────────┐
[ agitator ] ─────────────┘
```

Example:

```java
.deadline(
    seq -> seq.moveTo(target),   // deadline
    seq -> seq.intakeDeploy(),
    seq -> seq.hopperExtend()
)
```

---

# **Full Example Auto**

```java
public static Command build(SubsystemsRecord record, double maxSpeed, double maxAngularSpeed) {

    return new AutoSequence(record, maxSpeed, maxAngularSpeed)
        .moveTo(Nodes.Hub.RIGHT)
        .intakeDeploy()
        .moveTo(Nodes.Hub.LEFT)
        .intakeRetract()
        .moveTo(Nodes.Hub.CENTER)
        .shoot()
        .build();
}
```

This produces a clean, readable autonomous routine that students can easily modify.

---

# **Extending AutoSequence**

Students can add new high-level actions by writing methods like:

```java
public AutoSequence outtake() {
    steps.add(new CmdOuttake(record.intakeRoller()));
    return this;
}
```

Guidelines:

- Keep methods short and descriptive  
- Add one or more WPILib `Command`s to `steps`  
- Return `this` for fluent chaining  
- Avoid modifying movement logic or `build()`  

---

# **Summary**

The `AutoSequence` system provides:

- A clean, fluent API for writing autos  
- Built-in support for movement, intake, shooting, and timing  
- Parallel, race, and deadline groups  
- Easy extensibility for student-created actions  

This structure keeps autonomous code readable, maintainable, and powerful.