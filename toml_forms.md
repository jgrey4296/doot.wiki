---
title: Toml Forms of the various task components
status: draft
date: 2024-08-04
tags: 
---

# Tasks and Jobs

```toml
[[tasks.GROUPNAME]]
name      = "TASKNAME"
doc       = []
version   = "0.1"
ctor      = "task" # OR job
# Action Groups:
depend_on = []
setup     = []
actions   = []
cleanup   = []
# For Jobs:
head_actions = [] 

```

# CLI Params

```toml
# In a task spec
cli                      = [
    # set as a positional arg: doot TASK blah. (target == blah)
    { name="target", type="str", default="northernlion", positional=true }
    # with a constrained prefix: doot TASK --raise=major
    { name="raise", type="str", prefix="--", default="minor", desc="", constraints=["major", "minor", "patch"]},
    # bool flag: doot TASK -dry
    { name="dry",  type="bool", prefix="-", default=false, desc="" },
]
```

# Actions and Dependencies

Dependencies:

``` toml
# In an action group
depends_on = [
    # Require the task export::_.one.bib, with passed from current task
    { task="export::_.one.bib",   inject={fpath="fpath"} },
    # Require the task export::_.one.bib, but require the subtask to match key values
    # eg: task["task_fpath"] == subtask["sub_fpath"]
    { task="export::_.one.bib",   constraints={sub_fpath="task_fpath"} }
]
```


## Shell Actions and environments

```toml
actions = [
    # Create an environment context for a shell command,
    # adding it to sate as 'env'
    { do="dootle.python.mamba:MambaEnv", env_="env_name", update_="env"},
    # Use that env for a shell call. python wil be in that environment env
    { do="shell", args=["which", "python"], env_="env"},
]

```

# Key expansion

```toml 
# In actions
blah = "test"
test = "other"
actions = [
    # Literal, will print out 'blah'
    { do="log", msg="blah" },
    # An explicit key, will print out 'test':
    { do="log", msg="{blah}" },
    # An indirect key, will use the value 'other':
    # (because blah -> test, and {test} = other).
    { do="an.action", val_="blah" },
]

```

# Locations and Artifacts

```toml 
[[locations]]
LOCATION_KEY = "path/to/location"
KEY          = {file="path/to/file.txt", protected=true, cleanable=false, normOnLoad=false, abstract=false}
KEY          = "file:>path/to/file.txt"

# Local to doot.toml:
local_key = "path/to/loc"
# Absolute:
abs_key   = "/path/to/loc"
```

