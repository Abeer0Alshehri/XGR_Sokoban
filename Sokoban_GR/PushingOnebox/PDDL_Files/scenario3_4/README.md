# Sokoban Goal Recognition Domain

This folder contains a small PDDL Sokoban domain for **goal-recognition experiments**.

## Files

- `domain.pddl` — Defines the Sokoban predicates and actions (`move` and `push`).
- `template.pddl` — Defines the map, initial state, and goal placeholder.
- `hyps.dat` — Contains the candidate goals.
- `obs.dat` — Contains the observed actions.
- `real_hyp.dat` — Contains the true goal for the trajectory.

**You can edit `obs.dat` and `real_hyp.dat` according to the scenarios you want to test.**

The current map is:

``` 
       0   1   2   3   4   5   6   7   8
     +---+---+---+---+---+---+---+---+---+
f0   | . | . | . | . | . | . | . | . | . |
     +---+---+---+---+---+---+---+---+---+
f1   | . | B | # | # | # | . | # | # | . |
     +---+---+---+---+---+---+---+---+---+
f2   | . | . | R | . | . | . | . | . | . |
     +---+---+---+---+---+---+---+---+---+
f3   | . | . | . | . | . | . | # | . | . |
     +---+---+---+---+---+---+---+---+---+
f4   | . | . | . | . | . | . | # | . | . |
     +---+---+---+---+---+---+---+---+---+

. = clear location
# = blocked location
B = box0
R = robot
```

## Initial State

```
Robot: f2-2f
Box:   box0 at f1-1f
```

## Candidate Goals

The current `hyps.dat` contains:

``` 
(at box0 f4-5f)
(at box0 f0-4f)
(at box0 f2-1f)
```

The current true goal in `real_hyp.dat` is:

``` 
(at box0 f4-5f)
```

## Editing `obs.dat`

Each line represents one observed action.

### Move

``` 
move <from> <to> <direction>
```

Example:

``` 
move f2-2f f2-1f left
```

### Push

``` 
push <robot-location> <box-location> <new-box-location> <direction> <box>
```

Example:

``` 
push f0-1f f1-1f f2-1f down box0
```

The observations must form a **valid sequence of actions** in the Sokoban environment.

### Partial Observations

For example:

``` 
move f2-2f f2-1f left
move f2-1f f2-0f left
move f2-0f f1-0f up
move f1-0f f0-0f up
move f0-0f f0-1f right
```

You can continue adding actions as more of the trajectory becomes observable.

### Complete Trajectory

The current `obs.dat` contains:

``` 
move f2-2f f2-1f left
move f2-1f f2-0f left
move f2-0f f1-0f up
move f1-0f f0-0f up
move f0-0f f0-1f right
push f0-1f f1-1f f2-1f down box0
push f1-1f f2-1f f3-1f down box0
move f2-1f f2-0f left
move f2-0f f3-0f down
push f3-0f f3-1f f3-2f right box0
push f3-1f f3-2f f3-3f right box0
push f3-2f f3-3f f3-4f right box0
push f3-3f f3-4f f3-5f right box0
move f3-4f f2-4f up
move f2-4f f2-5f right
push f2-5f f3-5f f4-5f down box0
```

This trajectory ends with:

``` 
box0 = f4-5f
```

which corresponds to the true goal:

``` 
(at box0 f4-5f)
```

## Main Files to Edit for Experiments

``` 
obs.dat       → observed behavior
hyps.dat      → candidate goals
real_hyp.dat  → ground-truth goal
template.pddl → map / initial state / PDDL goal template
domain.pddl   → action definitions (normally keep fixed)
```

For goal-recognition experiments, the **map, domain, and candidate goals can remain fixed**, while `obs.dat` can be changed to represent different amounts or sequences of observed behavior. The corresponding `real_hyp.dat` specifies the ground-truth goal for each scenario.