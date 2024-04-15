# Authoring Jobs
Jobs are tasks whose actions eventually return a list of `DootTaskSpec`s to queue up.

## Subtasking

## Injecting values into subtask state

## Setting dependencies between subtasks

## Queuing the head


``` toml
[[tasks.job]]
name = "top"
ctor = "job"
actions = [
  # Queue some jobs here
  # Then either:
  {do="job.queue.head", base_="head_actions"}, # head actions clear changed file
  # Or use a separate head task definition:
  {do="job.queue.head", base="job::head.example"},
]
head_actions = [
  # Actions for the head
]


[[tasks.job]]
name = "head.example"
ctor = "task"
actions = [...]
```
