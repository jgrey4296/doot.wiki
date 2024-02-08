---
title: Task Examples
status: draft
date: 2024-02-08
tags: 
---


# Hello World
Because of course:
```toml
[[tasks.example]]
name                 = "hello.world"
version              = "0.1"
ctor                 = "task" 
doc                  = ["The Simplest Task"]
actions              = [
                     {do="log", msg="Hello World"}
]
```

## Hello World with the message as part of the spec
```toml
[[tasks.example]]
name                 = "hello.world"
version              = "0.2"
ctor                 = "task" 
doc                  = ["The Simplest Task"]
my_message           = "A Different Hello World"
actions              = [
                     {do="log", msg="{my_message}"}
]
```

## Hello world with a cli parameter for the message
Run it as `doot example::hello.world -text "this is my message"`
or `doot example::hello.world -t "this is my message"`.

```toml
[[tasks.example]]
name                 = "hello.world"
version              = "0.3"
ctor                 = "task" 
cli                  = [{ name="text", type="str", prefix="-", default="hello"}]
doc                  = ["The Simplest Task"]
actions              = [
                     {do="log", msg="{text}"}
]
```


# Calling local python actions:
```toml
[[tasks.example]]
name                 = "local.action"
version              = "0.1" 
ctor                 = "task"
doc                  = ["An example of importing local code for an action"] 
actions              = [{ do="taskcode.basic:simple"}]
```

Assuming there is a file under the `doot.toml` at `./.tasks/taskcode/basic.py`:
```python
import logging
printer = logging.getLogger("doot._printer")

def simple(spec, state):
    # spec is a doot.structs.DootActionSpec
    # state is a dict.
    printer.info("A Really basic action")
    # Add data back to the task state:
    return { "myVar" : 5 }

```


# Run an external command
Using [sh](https://sh.readthedocs.io/en/latest/):

```toml
[[locations]]
target = "{data}/subdir"

[[tasks.example]]
name                 = "call.ls"
version              = "0.1"   
ctor                 = "task" 
doc                  = ["call ls on the path expasion of 'target'"] # <list[str]>
actions              = [
{do="shell", args=["ls", "{target}"], update_="ls_result"},
{do="log", msg="ls returned: {ls_result}"},
]

```


# Create Dependencies between tasks
```toml
[[tasks.example]
name       = "top"
depends_on = ["example::hello.world"]
actions    = [
    { do="log", msg="This will be printed after saying hello world" }
]

```


# Walk a directory:
This uses the `job` task type.
Each `json` file found in the `data` directory, non-recursively,
will have an `example::file.log` task created for it.
This will then be triggered, logging out the message.
Finally, the message "And thats it" will be logged out.
```toml
[[locations]]
data = "data"

[[tasks.example]]
name   = "walker"
ctor   = "job"
mixins = ["job:walker"]
exts   = [".json"]
roots  = ["{data}"]
recursive = false
sub_task = "example::file.log"
head_task = "example::walk.finished"

[[tasks.example]]
name    = "file.log"
actions = [ { do="log", msg="Found the file: {fpath}" } ]

[[tasks.example]]
name    = "walk.finished"
actions = [ { do="log", msg="And thats it"} ]
```
