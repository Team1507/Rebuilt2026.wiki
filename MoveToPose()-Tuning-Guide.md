# MoveToPose() Tuning Guide  
*A practical guide for tuning the autonomous pose‑driving command.*

This page explains how the `MoveToPose()` command works and how to tune it so the robot moves smoothly, accurately, and consistently during autonomous routines.

The goal is to give students a clear mental model of the controller and a step‑by‑step process for tuning it.

---

# How the Controller Works

`MoveToPose()` drives the robot to a target pose using two independent control loops:

### 1. **Translation Control (X/Y movement)**  
The robot computes:

- The vector from its current position to the target  
- The distance to the target  
- A **PID controller** determines how fast to move based on that distance  
- A slowdown curve reduces speed as the robot approaches  
- A minimum speed floor prevents stalling  
- The final speed is applied in the direction of the target  

This produces smooth, straight‑line motion without oscillation or swirl.

### 2. **Rotation Control (heading)**  
A separate PID controller rotates the robot toward the target angle.

Translation and rotation run at the same time but do not interfere with each other.

---

# Why This Controller Is Easy to Tune

Students only need to tune:

- One PID loop for translation  
- One PID loop for rotation  
- A few intuitive slowdown parameters  

There are no separate X/Y PID loops and no complex holonomic math to understand.

---

# Tuning Parameters

## Translation PID (distance control)

| Parameter | Meaning |
|----------|---------|
| `XY_KP` | How strongly speed increases with distance |
| `XY_KI` | Integral term (usually 0) |
| `XY_KD` | Damping term to reduce oscillation |

### Symptoms & Fixes

| Symptom | Likely Cause | Fix |
|--------|--------------|-----|
| Robot oscillates or “searches” | KP too high, KD too low | Lower KP or increase KD |
| Robot feels sluggish | KP too low | Increase KP |
| Robot overshoots | KP too high | Lower KP |
| Robot vibrates near target | KD too low | Increase KD slightly |

---

## Rotation PID (heading control)

| Parameter | Meaning |
|----------|---------|
| `THETA_KP` | How aggressively the robot rotates |
| `THETA_KD` | Damping term |
| `THETA_KI` | Rarely used |

### Symptoms & Fixes

| Symptom | Likely Cause | Fix |
|--------|--------------|-----|
| Robot spins too aggressively | THETA_KP too high | Lower KP |
| Robot rotates too slowly | THETA_KP too low | Increase KP |
| Robot oscillates around final angle | THETA_KD too low | Add KD |

---

## Slowdown Curve (smooth approach)

The slowdown curve shapes how the robot decelerates as it approaches the target.

| Parameter | Meaning |
|----------|---------|
| `SLOWDOWN_START` | Distance at which slowdown begins |
| `SLOWDOWN_MIN` | Minimum slowdown multiplier |

### Symptoms & Fixes

| Symptom | Likely Cause | Fix |
|--------|--------------|-----|
| Robot slows too early | SLOWDOWN_START too large | Reduce it |
| Robot slows too late | SLOWDOWN_START too small | Increase it |
| Robot crawls too slowly | SLOWDOWN_MIN too small | Increase it |
| Robot doesn’t slow enough | SLOWDOWN_MIN too large | Decrease it |

---

## Minimum Speed Floor (prevent stalling)

When the robot is very close to the target, the PID output becomes tiny.  
A minimum speed floor ensures the robot keeps moving smoothly.

| Parameter | Meaning |
|----------|---------|
| `MIN_SPEED` | Minimum allowed speed inside ~20 cm |

### Symptoms & Fixes

| Symptom | Likely Cause | Fix |
|--------|--------------|-----|
| Robot jitters near target | MIN_SPEED too low | Increase MIN_SPEED |
| Robot overshoots | MIN_SPEED too high | Decrease MIN_SPEED |
| Robot never fully stops | MIN_SPEED too high | Decrease MIN_SPEED |

---

## Tolerances (when to stop)

| Parameter | Meaning |
|----------|---------|
| `POSITION_TOLERANCE_METERS` | How close the robot must be to finish |
| `ANGLE_TOLERANCE_RADIANS` | How close the angle must be |

### Symptoms & Fixes

| Symptom | Likely Cause | Fix |
|--------|--------------|-----|
| Robot “searches” at the end | Tolerance too small | Increase tolerance |
| Robot stops too early | Tolerance too large | Decrease tolerance |
| Robot wiggles trying to hit angle | Angle tolerance too small | Increase it |
| Robot stops facing wrong direction | Angle tolerance too large | Decrease it |

---

# Step‑By‑Step Tuning Procedure

## Step 1 — Tune Translation KP
1. Set:  
   ```
   XY_KP = 0.8
   XY_KD = 0.0
   ```
2. Run a 2–3 meter MoveToPose.
3. Increase KP until the robot moves confidently but not aggressively.

Goal:  
**Fast, straight motion with no oscillation.**

---

## Step 2 — Add KD to remove oscillation
If the robot overshoots or wiggles:

```
XY_KD = 0.05
```

Increase until oscillation disappears.

---

## Step 3 — Tune Slowdown Curve
Adjust:

- `SLOWDOWN_START`
- `SLOWDOWN_MIN`

Goal:  
**Smooth deceleration without crawling.**

---

## Step 4 — Tune Minimum Speed Floor
If the robot jitters near the target:

- Increase `MIN_SPEED`

If the robot overshoots:

- Decrease `MIN_SPEED`

---

## Step 5 — Tune Rotation PID
Start with:

```
THETA_KP = 1.0
THETA_KD = 0.0
```

Increase KP until rotation feels responsive.  
Add KD only if oscillation appears.

---

## Step 6 — Tune Tolerances
If the robot “searches” at the end:

- Increase `POSITION_TOLERANCE_METERS`
- Increase `ANGLE_TOLERANCE_RADIANS`

If the robot stops too early:

- Decrease them slightly.

---

# Common Problems & Solutions

### Robot oscillates near target
- XY_KP too high  
- XY_KD too low  
- MIN_SPEED too high  
- Tolerance too small  

### Robot slows too early
- SLOWDOWN_START too large  

### Robot crawls at the end
- MIN_SPEED too low  
- SLOWDOWN_MIN too low  

### Robot overshoots
- XY_KP too high  
- SLOWDOWN_START too small  
- MIN_SPEED too high  

### Robot rotates too aggressively
- THETA_KP too high  

---

# Final Notes

This controller is designed to be:

- Easy to understand  
- Easy to tune  
- Smooth and predictable  
- Reliable for autonomous routines  

Once tuned, it produces clean, straight‑line motion with stable rotation and consistent stopping behavior.