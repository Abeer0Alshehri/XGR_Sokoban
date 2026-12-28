# Sokoban Goal Recognition Domain

This folder contains a PDDL Sokoban domain for **goal-recognition experiments with two boxes**.

The domain supports **single-box pushing** and **two-box pushing**.

## Files

- `domain.pddl` — Defines the Sokoban predicates and actions (`move`, `pushOne`, and `pushTwo`).
- `template.pddl` — Defines the map, initial state, and goal placeholder.
- `hyps.dat` — Contains the candidate joint goals.
- `obs.dat` — Contains the observed actions.
- `real_hyp.dat` — Contains the true joint goal for the trajectory.

**You can edit `obs.dat` and `real_hyp.dat` according to the scenarios you want to test.**

## Current Map

``` 
       0   1   2   3   4   5   6   7   8
     +---+---+---+---+---+---+---+---+---+
f0   | # | . | . | . | . | # | . | . | . |
     +---+---+---+---+---+---+---+---+---+
f1   | # | . | . | . | . | . | . | . | . |
     +---+---+---+---+---+---+---+---+---+
f2   | . | . | B | . | . | # | . | . | . |
     +---+---+---+---+---+---+---+---+---+
f3   | . | . | . | B | . | # | . | . | . |
     +---+---+---+---+---+---+---+---+---+
f4   | . | . | . | . | R | # | . | . | . |
     +---+---+---+---+---+---+---+---+---+

. = clear location
# = blocked location
B = box
R = robot
```

## Initial State

``` 
Robot: f4-4f

box0: f2-2f
box1: f3-3f
```

## Candidate Goals

The current `hyps.dat` contains six possible **joint goals**:

``` 
(at box0 f0-8f), (at box1 f1-8f)
(at box0 f4-0f), (at box1 f4-1f)
(at box0 f4-1f), (at box1 f4-0f)
(at box0 f1-8f), (at box1 f0-8f)
(at box0 f2-4f), (at box1 f3-4f)
(at box0 f3-4f), (at box1 f2-4f)
```

The current true goal in `real_hyp.dat` is:

``` 
(at box0 f0-8f), (at box1 f1-8f)
```

This means the intended final configuration is:

``` 
box0 = f0-8f
box1 = f1-8f
```

## Editing `obs.dat`

Each line represents one observed action.

### Move

``` 
move <from> <to> <direction>
```

Example:

``` 
move f4-4f f4-3f left
```

### Push One Box

``` 
pushOne <robot-location> <box-location> <new-box-location> <direction> <box>
```

Example:

``` 
pushOne f4-3f f3-3f f2-3f up box1
```

This action pushes one box by one location.

### Push Two Boxes

``` 
pushTwo <robot-location> <first-box-location> <first-new-location> <second-new-location> <direction> <first-box> <second-box>
```

Example:

``` 
pushTwo f1-1f f1-2f f1-3f f1-4f right box0 box1
```

This action pushes two adjacent boxes together in the same direction.

The observations must form a **valid sequence of actions** in the Sokoban environment.

## Partial Observations

For example:

``` 
move f4-4f f4-3f left
pushOne f4-3f f3-3f f2-3f up box1
pushOne f3-3f f2-3f f1-3f up box1
```

You can continue adding actions as more of the trajectory becomes observable.

## Complete Trajectory

The current `obs.dat` contains:

``` 
move f4-4f f4-3f left
pushOne f4-3f f3-3f f2-3f up box1
pushOne f3-3f f2-3f f1-3f up box1
move f2-3f f3-3f down
move f3-3f f3-2f left
pushOne f3-2f f2-2f f1-2f up box0
move f2-2f f2-1f left
move f2-1f f1-1f up
pushTwo f1-1f f1-2f f1-3f f1-4f right box0 box1
pushTwo f1-2f f1-3f f1-4f f1-5f right box0 box1
pushTwo f1-3f f1-4f f1-5f f1-6f right box0 box1
pushTwo f1-4f f1-5f f1-6f f1-7f right box0 box1
pushTwo f1-5f f1-6f f1-7f f1-8f right box0 box1
move f1-6f f2-6f down
move f2-6f f2-7f right
pushOne f2-7f f1-7f f0-7f up box0
move f1-7f f1-6f left
move f1-6f f0-6f up
pushOne f0-6f f0-7f f0-8f right box0
```

This trajectory ends with:

``` 
box0 = f0-8f
box1 = f1-8f
```

which corresponds to the true joint goal:

``` 
(at box0 f0-8f), (at box1 f1-8f)
```

## Main Files to Edit for Experiments

```  
obs.dat       → observed behavior
hyps.dat      → candidate joint goals
real_hyp.dat  → ground-truth joint goal
template.pddl → map / initial state / PDDL goal template
domain.pddl   → action definitions (normally keep fixed)
```

For goal-recognition experiments, the **domain, map, initial state, and candidate goals can remain fixed**, while `obs.dat` can be changed to represent different amounts or sequences of observed behavior. The corresponding `real_hyp.dat` specifies the ground-truth joint goal for each scenario.