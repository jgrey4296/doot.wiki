# CLI Parameters
CLI Parameters are parsed by the class/plugin specified in `setttings.general.loaders.parser`,
or if that fails, `doot.parsers.flexible:DootFlexibleParser`.
This is typically done after loading plugins, commands, and tasks in the `Overlord`s initialisation.

The Parser runs through the `sys.argv`, attempting to apply each string, in the following order:
- `Overlord` sourced `ParamSpec`s.
- `Command`  sourced `ParamSpec`s.
- Queued `Task` sourced `ParamSpec`s.

Thus, the doot call:

``` sh
doot --verbose run -step simple::task --file=a/file other::task --file=different/file
```

Will set the `Overlord` to `verbose`,
the `RunCmd` to `step` through tasks,
the `simple::task` will be executed on `a/file`,
while `other::task` will be executed on `different/file`.

## Declaring parameters for Task Specifications

In TOML, a specific task specification can register parameters by including
a `cli` list in it's specification:

``` toml
[[tasks.example]]
name    = "blah"
cli     = [ {name="file", default="doot.toml", type="str", prefix="-", positional=false} ]
actions = [
    { do="log", msg="The cli arg was: {file}" }
]
```

Here, the `example::blah` task can take a `-file` parameter.
It is optional (because it has a `default` value).
It is a `str`, and it must be set as `-file {a value}`, because it is not `positional`.

When `doot example::blah` is called, the output will be "The cli arg was: doot.toml".
When `doot example::blah -file a/test/file.txt` is called, the output will be "The cli arg was: a/test/file.txt".

### Toml CLI Param Spec
The logic and parameters of a cli argument (declared in toml) is managed by `doot._structs.param_spec:ParamSpec`.

It implements a `maybe_consume(self, args:list, data:dict)->int` method,
which updates a dictionary if any args can be used by it, returning the number of args it has consumed.

A `ParamSpec` has:
- a `name`
- a `type`
- a `default`
- a `prefix`, default `-`, thus `-file`
- a `separator` when using an assignment prefix (default `--`), allowing `--file=value`
- a `desc`, allowing for description when calling `--help` on a command or task.
- `positional`, allowing it to be set without naming it on the cli.

## Declaring parameters for Task Classes
Task Classes declare their parameters by implementing a class property `param_specs`.
For example, the `BaseTask` implementation does so like this:

``` python
# cls.build_param is a mixin method from doot.mixins.param_spec:ParamSpecMaker_m

@classmethod
@property
def param_specs(cls) -> list[ParamSpec]:
    """  make class parameter specs  """
    return [
        cls.build_param(name="help",    default=False,       implicit=True, prefix="--"),
        cls.build_param(name="debug",   default=False,       implicit=True, prefix="--"),
        cls.build_param(name="verbose", default=0, type=int, implicit=True, prefix="--")
        ]
```

So all tasks should have `--help`, `--debug`, and `--verbose` cli parameters.

## Declaring parameters for Commands
Commands can accept cli args.
This is achieved by implementing the property `param_specs`, which returns a list of `ParamSpec`s.
There is a helper mixin, `doot.mixins.param_spec:ParamSpecMaker_m` which adds the static method
`build_param` from kwargs.

Thus the run command implements:
``` python
@property
def param_specs(self) -> list:
    return super().param_specs + [
        self.build_param(name="step", default=False),
        self.build_param(name="interrupt", default=False),
        self.build_param(name="dry-run", default=False),
        self.build_param(name="confirm", default=False),
        self.build_param(prefix=1, name="target", type=list[str], default=[]),
        ]
```

