# Authoring Jobs
Jobs are a form of task with extra permissions when it comes to the task tracker.
Specifically: Jobs can return `TaskSpecs` from their `actions` block to queue newly made tasks.

Jobs are specified with a different `ctor` value:
``` toml
[[tasks.agroup]]
name = "my.job"
ctor = "job"
...
```


Jobs also implicitly are built into three structures, the `body`, the `head`, and the `cleanup`.
- The `body` runs the `depends_on`, `setup`, and `actions` blocks, and queues returned tasks.
- The `head` automatically depends on all new tasks, and runs when they are complete. 
- The `cleanup` automatically depends on the `head`, and is only created when a job spec has a `cleanup` block of actions or task relations. 

## Execution path walkthrough
Thus the execution path of a job `example::job` looks like:
> Queue `example::job` 
> Dependencies of `example::job` are run.
> Entry condition checks in of the `depends_on` block are run.
> `setup` actions are run.
> The `actions` block is run. Actions can return lists of `TaskName`s or `TaskSpec`s.
> New subtasks are queued.
> `example::job..$head$` and `example::job..$head$.cleanup` are queued.
> The task network is re-expanded to incorporate the newly queued tasks.
> Subtasks are executed.
> `example::job..$head$` is executed when all subtasks are finished.
> `example::job..$head$.cleanup` is executed.

## Subtasking
To Generate subtasks, all a job needs to do is return a list of already registered `TaskName`s,
or `TaskSpec`s to register.
A Custom Action could be a simple as:

``` python
from doot.structs import TaskName, TaskSpec

def my_simple_subtasker(spec, state):
  return [
    TaskName.build("example::subtask"),
    TaskSpec.build({"name":"simple::spec", "actions": [{"do":"log", "msg":"My Simple Subtas"}]})
  ]

```

There are, however, helper actions: `job.queue`, `job.expand`, `job.gen`, `job.limit`, `job.match`, `job.injector`, `job.inject.path.elements`, `job.inject.shadow`.

## Injecting values into subtask state


## Setting dependencies between subtasks



