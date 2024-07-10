
# Doot Enums and Flags
Doot uses a number of enums and flags for certain operations

## Enums
### ActionResponse_e
This allows actions to return additional information beyond state updates.
`SKIP` instructs the runner to skip remaining actions, but not fail the task.
`FAIL` instructs the runner to fail the task.
### EdgeType_e
Edges of the task network can be between abstract and concrete task nodes, and artifact nodes.

### ExecutionPolicy_e
A Tracker can use different policies to simulate a task plan.
This enumerates them to `PRIORITY`, `DEPTH` and `BREADTH`.
### LoopControl_e
Some looping constructs have more options than just continue and stop.
For example, walking a directory tree.
A predicate may specify whether to include the current file/directory as a result or not,
and whether to stop this branch of the walk here, or continue down.

This is encoded in the `LoopControl_e` enum as:
- `yesAnd` : include the current, continue on down.
- `yes`    : include the current, but don't continue down.
- `noBut`  : don't include the current, but do continue down.
- `no`     : don't include the result, don't go down.

`True` is a synonym for `yesAnd`.
`False` is a synonym for `No`.
### QueueMeta_e
This allows for tasks to describe when they are queued for execution.
`default` means when they are explicitly requested to be queued.
`onRegister` means automatically when they are registered.
`reactive` is when an adjacent node in the task network succeeds.
`reactiveFail` is when an adjacent node fails.


`auto` is a synonym for `onRegister`
### RelationMeta_e
Tasks can be dependent on other tasks,
or be depend on by other tasks.

This enum encodes those, with synonyms,
as (has) `dependencyOf` and (is) `requirementFor`.

In the sentence "? has a {relation} {task}".
Thus:
> cake   has a dependencyOf baking.
> baking is  a requirementFor cake.

Alternatively, by synonyms:
> cake after baking.
> baking before cake.
### TaskStatus_e
This enum provides a general set of states a task can be in.
It is named *status* to differentiate it from a task's *state*, which is it's dictionary of
value assignments during execution.



## Flags
### TaskMeta_f
These are flags which can be combined to describe attributes of a task.
eg: i'ts a job, or internal, or the generated head of a job.
### LocationMeta_f
Metadata categories used to describe locatons.
Particularly whether the location is a file or directory,
whether it is abstract or concrete,
and whether it is protected from overwrites.
### Report_f
These are flags to help execution reporters categorize events and filter them for output.


