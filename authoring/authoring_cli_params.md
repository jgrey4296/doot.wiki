# Authoring CLI Parameters for tasks

Tasks can declare CLI Parameters in two ways: In python, or in their Toml Definition.

- In python, by overriding the `build_param` method of a task class.
- Meanwhile in TOML, by adding a dict to the task's `cli` list.

``` toml
[[tasks.example]]
name = "blah"
cli = [ {name="file", default="doot.toml", type="str", prefix="-", positional=false} ]
```

