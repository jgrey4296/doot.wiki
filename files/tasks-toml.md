---
title: Tasks
status: draft
date: 2023-12-11
tags: 
---

The General form of a Task in TOML is:
```toml



```


There are required, optional, and extra components in this spec.

# Required 

Name, version, ctor

# Optional 

## Documentation

## Dependencies

Dependencies use the 'depends-on' and 'required-for' toml keys.
They specify either a task that has to be run before another task can be run. eg: ```depends-on = ["example::task"]```
They can also specify artifacts (currently files) that have to exist first. eg: ```depends-on = ["file://{data}/something.json"]```
You can also customise a task, adding values into a specialized version of the dependency's `extra` components. eg:
```toml
[tasks.example]
name       = "head"
depends-on = [ {task="example::customise.this, msg="Doot"} ]
...

[tasks.example]
name = "customise.this"
msg = "Hello"
actions = [ { do="log" }]
...

```
The above will create a custom "example::customise.this" task, that says "Doot" instead of "Hello".


## Actions

## Queue Behaviour

## Priority

## Print Levels


# Extra 

