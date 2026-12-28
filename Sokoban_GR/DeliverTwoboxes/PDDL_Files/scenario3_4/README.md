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
(at box0 f0-8f), (at box1 f3-5f)
(at box0 f0-2f), (at box1 f3-5f)
(at box0 f0-2f), (at box1 f0-8f)

(at box0 f2-0f), (at box1 f0-2f)
(at box0 f2-0f), (at box1 f3-5f)
(at box0 f2-0f), (at box1 f0-8f)

(at box0 f3-5f), (at box1 f0-2f)
(at box0 f3-5f), (at box1 f2-0f)
(at box0 f3-5f), (at box1 f0-8f)

(at box0 f0-8f), (at box1 f0-2f)
(at box0 f0-8f), (at box1 f2-0f)
(at box0 f0-2f), (at box1 f2-0f)
```

The current true goal in `real_hyp.dat` is:

``` 
(at box0 f0-8f), (at box1 f3-5f)
```

This means the intended final configuration is:

``` 
box0 = f0-8f
box1 = f3-5f
```

## Editing `obs.dat`

Each line represents one observed action.

### Move

``` 
move <from> <to> <direction>
```

Example:

``` 
move f2-5f f3-5f down
```

### Push

``` 
push <robot-location> <box-location> <new-box-location> <direction> <box>
```

Example:

``` 
push f1-3f f1-4f f1-5f right box0
```

The observations must form a **valid sequence of actions** in the Sokoban environment.

### Partial Observations

For example:

``` 
move f2-5f f3-5f down
move f3-5f f3-4f left
move f3-4f f3-3f left
move f3-3f f2-3f up
move f2-3f f1-3f up
```

You can continue adding actions as more of the trajectory becomes observable.

### Complete Trajectory

The current `obs.dat` contains:

``` 
move f2-5f f3-5f down
move f3-5f f3-4f left
move f3-4f f3-3f left
move f3-3f f2-3f up
move f2-3f f1-3f up
push f1-3f f1-4f f1-5f right box0
push f1-4f f1-5f f1-6f right box0
push f1-5f f1-6f f1-7f right box0
push f1-6f f1-7f f1-8f right box0
move f1-7f f2-7f down
move f2-7f f2-8f right
push f2-8f f1-8f f0-8f up box0
move f1-8f f1-7f left
move f1-7f f1-6f left
move f1-6f f1-5f left
move f1-5f f1-4f left
push f1-4f f2-4f f3-4f down box1
move f2-4f f2-3f left
move f2-3f f3-3f down
push f3-3f f3-4f f3-5f right box1
```

This trajectory ends with:

``` 
box0 = f0-8f
box1 = f3-5f
```

which corresponds to the true joint goal:

``` 
(at box0 f0-8f), (at box1 f3-5f) 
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