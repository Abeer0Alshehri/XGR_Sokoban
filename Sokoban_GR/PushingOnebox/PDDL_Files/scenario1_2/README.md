# Sokoban Goal Recognition Domain

This folder contains a small PDDL Sokoban domain for **goal-recognition experiments**.

## Files

- `domain.pddl` — Defines the Sokoban states and actions.
- `template.pddl` — Defines the map, initial state, and goal placeholder.
- `hyps.dat` — Contains the candidate goals.
- `obs.dat` — Contains the observed actions. 
- `real_hyp.dat` — Contains the true goal for the trajectory.

** you can edit obs.dat and real_hyp.dat according to the scenarios you want to test**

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
(at box0 f0-4f)
(at box0 f2-1f)
(at box0 f4-5f)
```

The current true goal in `real_hyp.dat` is:

``` 
(at box0 f0-4f)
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
push f2-1f f1-1f f0-1f up box0
```

The observations must form a **valid sequence of actions**.

### Partial observations

For example:

```
move f2-2f f2-1f left
push f2-1f f1-1f f0-1f up box0
```

Continue adding actions until the complete trajectory is observed.

### Complete trajectory

```
move f2-2f f2-1f left
push f2-1f f1-1f f0-1f up box0
move f1-1f f1-0f left
move f1-0f f0-0f up
push f0-0f f0-1f f0-2f right box0
push f0-1f f0-2f f0-3f right box0
push f0-2f f0-3f f0-4f right box0
```

This trajectory ends with:

```
box0 = f0-4f
```

which corresponds to the true goal:

```
(at box0 f0-4f)
```



### Main files to edit for experiments

```
obs.dat       → observed behavior
hyps.dat      → candidate goals
real_hyp.dat  → ground-truth goal
template.pddl → map / initial state / PDDL goal template
domain.pddl   → action definitions (normally keep fixed)
```
