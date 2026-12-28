# Sokoban Goal Recognition Domain

This folder contains a small PDDL Sokoban domain for **goal-recognition experiments with two boxes**.

## Files

- `domain.pddl` — Defines the Sokoban predicates and actions (`move` and `push`).
- `template.pddl` — Defines the map, initial state, and goal placeholder.
- `hyps.dat` — Contains the candidate joint goals.
- `obs.dat` — Contains the observed actions.
- `real_hyp.dat` — Contains the true joint goal for the trajectory.

**You can edit `obs.dat` and `real_hyp.dat` according to the scenarios you want to test.**

The current map is:

``` 
       0   1   2   3   4   5   6   7   8
     +---+---+---+---+---+---+---+---+---+
f0   | # | # | . | # | . | . | # | . | . |
     +---+---+---+---+---+---+---+---+---+
f1   | # | # | . | . | B | . | . | . | . |
     +---+---+---+---+---+---+---+---+---+
f2   | . | . | . | . | B | R | # | . | . |
     +---+---+---+---+---+---+---+---+---+
f3   | # | # | # | . | . | . | # | . | . |
     +---+---+---+---+---+---+---+---+---+

. = clear location
# = blocked location
B = box
R = robot
```

## Initial State

``` 
Robot: f2-5f

box0: f1-4f
box1: f2-4f
```

## Candidate Goals

The current `hyps.dat` contains 12 possible **joint goals**:

``` 
(at box0 f0-2f), (at box1 f2-0f)
(at box0 f0-2f), (at box1 f3-5f)
(at box0 f0-2f), (at box1 f0-7f)

(at box0 f2-0f), (at box1 f0-2f)
(at box0 f2-0f), (at box1 f3-5f)
(at box0 f2-0f), (at box1 f0-7f)

(at box0 f3-5f), (at box1 f0-2f)
(at box0 f3-5f), (at box1 f2-0f)
(at box0 f3-5f), (at box1 f0-7f)

(at box0 f0-7f), (at box1 f0-2f)
(at box0 f0-7f), (at box1 f2-0f)
(at box0 f0-7f), (at box1 f3-5f)
```

The current true goal in `real_hyp.dat` is:

``` 
(at box0 f0-2f), (at box1 f2-0f)
```

This means that the intended final configuration is:

``` 
box0 = f0-2f
box1 = f2-0f
```

## Editing `obs.dat`

Each line represents one observed action.

### Move

``` 
move <from> <to> <direction>
```

Example:

``` 
move f2-4f f2-5f right
```

### Push

``` 
push <robot-location> <box-location> <new-box-location> <direction> <box>
```

Example:

``` 
push f2-5f f2-4f f2-3f left box1
```

The observations should form a **valid sequence of actions** in the Sokoban environment.

### Partial Observations

For example:

``` 
push f2-5f f2-4f f2-3f left box1
move f2-4f f2-5f right
move f2-5f f1-5f up
```

You can continue adding actions as more of the trajectory becomes observable.

### Complete Trajectory

The current `obs.dat` contains:

``` 
push f2-5f f2-4f f2-3f left box1
move f2-4f f2-5f right
move f2-5f f1-5f up
push f1-5f f1-4f f1-3f left box0
push f1-4f f1-3f f1-2f left box0
move f1-3f f1-4f right
move f1-4f f2-4f down
push f2-4f f2-3f f2-2f left box1
push f2-3f f2-2f f2-1f left box1
push f2-2f f2-1f f2-0f left box1
move f1-2f f2-2f right
push f2-2f f1-2f f0-2f up box0
```

The intended final configuration is:

``` 
box0 = f0-2f
box1 = f2-0f
```

which corresponds to the true joint goal:

``` 
(at box0 f0-2f), (at box1 f2-0f)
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

## Important Note

Before using the current `obs.dat` as a **valid complete trajectory**, check the following two details in `template.pddl` and `obs.dat`:

1. `f2-5f` is the initial robot location, but it is not marked as `clear` in `template.pddl`. However, the trajectory later contains:
   ``` 
   move f2-4f f2-5f right
   ```
   Since `move` requires the destination to be `clear`, `f2-5f` should be marked `clear` if this move is intended to be valid.

2. The observation:
   ``` 
   move f1-2f f2-2f right
   ```
   uses direction `right`, but moving from `f1-2f` to `f2-2f` is a **down** movement. If the intended movement is from `f1-2f` to `f2-2f`, it should be:
   ``` 
   move f1-2f f2-2f down
   ```