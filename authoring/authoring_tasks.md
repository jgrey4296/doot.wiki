# Authoring Tasks
Tasks are defined in toml files. the `doot stub` command makes writing them easier.

Additional keys can be added as needed, they are turned into `extra` data,
which can be expanded like any other spec or state key. 

## Passing state to dependencies

The following task takes a cli parameter of a path, and uses that to require
dependencies to use the cli parameter:

```toml
[[tasks.agroup]]
name = "my.task"
cli  = [{ name="fpath", type="str", prefix="-", default="", desc="", positional=false  }]
depends_on = [
    # Depend on agroup::my.subtask, with my.task's 'fpath' injected
    # as my.subtask's 'the_path'
    {task="agroup::my.subtask", inject={the_path="fpath"}}
]

[[tasks.agroup]]
name = "my.subtask"
actions = [
    # Even though my.subtask has no explicit 'the_path' state, this will
    # be generated and work.
    { do="log", msg="The path is {the_path}" },
]
```
