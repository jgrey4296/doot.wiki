# Building The Task Network

## 0: Network Components
- Edges
- Task Nodes
- Job Nodes
- Abstract Artifact Nodes
- Concrete Artifact Nodes
- Transformer Nodes

## 1: Initialisation
A `TaskTracker_i` and `TaskLoader_p` are created.

## 2: Loading and Registration
Toml's are loaded and passed into the `TaskLoader_p`, which creates abstract `TaskSpec`s.
These are then registered into the `TaskTracker_i`.

## 3: Initial Queuing
With tasks registered, they can be queued by name. 
This takes abstract `TaskSpec`s and instantiates them into concrete versions.
These concrete versions are then added to the task network.

## 4: Expansion
After tasks are queued, `TaskTracker_i.build_network` can be called.
This expands each task's dependencies from names into abstract `TaskSpec`s, 
which are then instantiated and added to the network.

## 5: Validation
After building the network, it is validated to ensure all nodes are expanded,
and all nodes are concrete.

## 6: Running and Updating
Finally, tasks and jobs can be retrieved and executed.
If a job produces new tasks, these are queued, expanded, and validated before continuing.

# The Run Command

# The Tracker

# The Runner
