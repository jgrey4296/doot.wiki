# Authoring Pre-Commit Hooks #

[Pre-Commit](https://pre-commit.com/) is useful.
It allows you to specify local hooks in the `.pre-commit-config.yaml`.
Thus:

``` yaml
repos:
- repo: local
  hooks:
    - id: simple.msg
      name: simple.msg
      description: simple msg
      language: system
      entry: mamba run "-n" "doot-env" doot "test::simple.msg"
      always_run: true
      verbose: true
      require_serial: true
      stages: [prepare-commit-msg]
    - id: simple.pre
      name: simple.pre
      description: simple pre commit check
      language: system
      entry: mamba run "-n" "doot-env" doot "test::simple.precommit"
      always_run: true
      verbose: true
      pass_filenames: true
      require_serial: true
      stages: [pre-commit]
```


With the corresponding tasks:

``` toml
[[tasks.test]]
name         = "simple.msg"
ctor         = "task"
cli          = [{ name="msgfile", type="str", default="", positional=true},]
print_levels = { head="INFO", build="INFO", execute="INFO", sleep="INFO", action="INFO" }
actions      = [
        {do="log", msg="Got: {msgfile}" },
        {do="doot.actions.io:AppendAction", args=["## EXAMPLE DOOT MSG ADD"], to="{msgfile}"},
]


[[tasks.test]]
name         = "simple.precommit"
ctor         = "task"
cli          = [{ name="changed", type="list", default=[], positional=true}]
print_levels = { head="INFO", build="INFO", execute="INFO", sleep="INFO", action="INFO" }
actions      = [
        {do="log", msg="Changed files: {rest} "},
]

```

Note the positional argument in `simple.msg` to target the commit message file,
and the multi positional argument in `simple.precommit` to take a list of all changed files.

Remember to install with `pre-commit install -t prepare-commit-msg -t pre-commit`
