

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

# TODO Run a python command in a specified environment

``` toml
[[locations]]
build     = "dist"
dist_key  = "~/.config/secrets/pypi/token.asc"

[[tasks.dist]]
name     = "bump"
version  = "0.1"
ctor     = "task"
cli = [
    { name="raise", type="str", prefix="--", default="minor", desc="", constraints=["major", "minor", "patch"]},
    { name="dry",  type="bool", prefix="-", default=false, desc="" },
]
env_name = "distributor"
actions  = [
        {do="dootle.python.mamba:MambaEnv", env_="env_name", update_="env"},
        {do="shell", args=["bumpver", "update", "--{raise}"], env_="env"},
]


[[tasks.dist]]
name                   = "build"
version                = "0.1"                          # <str>
ctor                   = "task"                         # <str>
env_name               = "distributor"
match_re               = 's/^pypi\s+\=\s+(.+)/\1/p'
inject                 = ["env_name", "match_re"]                   # <list[str]>
queue_behaviour        = "default"                      # <str>                default | auto | reactive
actions                = [
                     {do="dootle.python.mamba:MambaEnv", env_="env_name", update_="env"},
                     # Build
                     {do="shell", args=["python", "-m", "build", "."], env_="env"},
                     # Get pypi token
                     {do="doot.actions.shell:DootShellBake", args=["gpg", "-q", "-d", "{dist_key}"], update_="gpg", env=false},
                     {do="doot.actions.shell:DootShellBake", args=["sed", "-n", "-E", "{match_re}"], in_="gpg", update_="token", env=false},
                     {do="doot.actions.shell:DootShellBakedRun",  in_="token", update_="token_str"},
                     # Upload to pypi
                     {do="shell", args=["twine", "upload", "-u", "__token__", "-p", "{token_str}", "--skip-existing", "--non-interactive", "{build}/*"], env_="env"},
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

## TODO Walk a directory, matching file extension to task

``` toml

[[locations]]
data = "data"


[[tasks.bloo]]
name                 = "blah"
version              = "0.1"                                          # <str>
ctor                 = "job"                                          # <str>
mixins               = ["job:match", "job:walker"]                    # <list>               mix in additional capabilities
inject               = ["fpath"]                                             # <list[str]>
queue_behaviour      = "default"                                      # <str>                default | auto | reactive
exts                 = [".json", ".bib", ".txt"]                      # <list[str]>
print_levels         = {execute="INFO"}
roots                = ["{data}"]                                     # <list[str|pl.Path]>  Places the Walker will start
recursive            = true                                          # <bool>
match_fn             = "ext"                                          # <callable>            : Callable[[job, spec], TaskName]. identity|ext|coderef
match_field          = "fpath"                                   # <str>                The task state field to use for mapping
match_map            = { ".json"="bloo::json.handler", ".bib"="bloo::bib.handler", ".txt"="bloo::txt.handler"}

[[tasks.bloo]]
name = "json.handler"
ctor = "task"
# print_levels = {execute="INFO", action="INFO"}
actions = [
        {do="log", msg="Json Handler for: {fpath}"},
]

[[tasks.bloo]]
name = "bib.handler"
ctor = "task"
# print_levels = {execute="INFO", action="INFO"}
actions = [
        {do="log", msg="Bib Handler for: {fpath}"},
]

[[tasks.bloo]]
name = "txt.handler"
ctor = "task"
# print_levels = {execute="INFO", action="INFO"}
actions = [
        {do="log", msg="Txt Handler for: {fpath}", level="WARN"},
]
```

## TODO Walk a directory, with a custom file filter 

``` toml
[[tasks.example]]
name                       = "walker.filtered"
version                    = "0.1"                                # <str>
ctor                       = "job"                             # <type>
mixins                     = ["job:walker"]
doc                        = ["Example of a file system walker", "using a local filter function"]
exts                       = [".bib"]                             # <list[str]>
roots                      = ["{data}"]                           # <list[str|pl.Path]>  Places the globber will start
accept_fn                  = "tasks_code.basic:glob_filter"
recursive                  = true
sub_task                   = "example::_walker.subtask"
head_task                  = "example::_walker.end"
print_levels               = {head="INFO"}

[[tasks.example]]
name                 = "_walker.subtask"
version              = "0.1"                # <str>
ctor                 = "task"               # <type>
doc                  = ["The subtask used for the walker task"]
print_levels         = {head="INFO", action="WARN", execute="INFO"}
actions              = [
                     { do="log", msg="fname value: {fname}"}
]                   # <list[Any]>

[[tasks.example]]
name                 = "_walker.end"
version              = "0.1"                # <str>
ctor                 = "task" # <type>
doc                  = ["The task run at the end of walking the file system"]
print_levels         = {head="INFO"}
actions              = [
                     { do="log", msg="Finished Filtered Glob"}
]                   # <list[Any]>
```

## TODO Walk a directory, selecting the 10 files with the oldest mod time

``` toml
## bibtex.toml -*- mode: conf-toml -*-

[[tasks.bib]]
name                 = "format"
version              = "0.1"                                                                # <str>
ctor                 = "job"                                                                # <type>
mixins               = ["job:limit", "job:walker", "job:terse"]
doc                  = ["Load each bib file and reformat it"]                               # <list[str]>
print_levels         = {action="WARN", execute="WARN"}                                      # <Dict: {'action', 'execute', 'build', 'sleep', 'head'}>
inject               = ["fpath", "fstem", "fname"]                                          # <('list',)>
roots                = ["{bib}"]                                                            # <list[str|pl.Path]>  Places the job:walker will start
exts                 = [".bib"]                                                             # <list[str]>
early_select_fn      = "identity"                                                           # <callable>            : Callable[[job, spec], bool]
late_select_fn       = "task_code.selector:oldest"                                          # <callable>            : Callable[[job, list[spec]], list[spec]. all, random, or coderef
select_limit_type    = "soft"                                                               # <str>                hard | soft
select_limit         = 10                                                                   # <int|None>
sub_actions          = [
                     { do="dootle.bibtex.v2:BibtexInitAction",   update_="bib_db"},
                     { do="task_code.bibtex:build_parse_stack",  update_="parse_stack"},
                     { do="task_code.bibtex:build_write_stack",  update_="write_stack" },
                     { do="dootle.bibtex.v2:BibtexLoadAction",   from_="fpath",     update_="bib_db",   parse_stack_="parse_stack" },
                     { do="dootle.bibtex.v2:BibtexToStrAction",  from_="bib_db",    update_="bib_text", write_stack_="write_stack" },
                     { do="write!", from_="bib_text", to="{fpath}"},
]                                                                                                                         # <str>

```

# TODO pass arguments to dependant tasks

``` toml
[[tasks.automake]]
name         = "builder"
version      = "0.1"
ctor         = "task"
doc          = ["A simple task that says hello"]
blah         = "hello"
print-levels = {head="INFO", execute="INFO", action="WARN"}
actions      = [{do="log", msg="Builder says: {blah}"}]

[[tasks.automake]]
name                 = "head"
version              = "0.1"                # <str>
ctor                 = "task"               # <type>
doc                  = ["a task that generates custom automake::builder tasks to say other things, just before task run time."]
actions              = [{ do="log", msg="main task" }]
depends_on           = [
                     {task="automake::builder", blah="blee"},
                     {task="automake::builder", blah="second"},
                     {task="automake::builder", blah="aweg"},
]

```

# TODO autoqueue tasks

``` toml

[[tasks.autoqueue]]
name                 = "auto.pre"
version              = "0.1"                                                             # <str>
ctor                 = "task"                                                            # <type>
doc                  = ["This runs without the user calling it"]                         # <list[str]>
actions              = [{do="log", msg="autoqueued pre-task running"}]                   # <list[Any]>
priority             = 5                                                                 # <int>
print_levels         = {head="INFO", execute="INFO", action="WARN"}                      # <Dict: {'head', 'build', 'action', 'execute', 'sleep'}>
queue_behaviour      = "auto"                                                            # <bool>

[[tasks.autoqueue]]
name                 = "auto.post"
version              = "0.1"                                                                  # <str>
ctor                 = "task"                                                                 # <type>
doc                  = ["this runs only if the dependent task runs"]                          # <list[str]>
actions              = [{do="log", msg="autoqueued post-task running"}]                       # <list[Any]>
depends-on           = ["autoqueue::head"]
priority             = 5                                                              # <int>
print_levels         = {head="INFO", execute="INFO", action="WARN"}                   # <Dict: {'head', 'build', 'action', 'execute', 'sleep'}>
queue_behaviour      = "reactive"                                                     # <bool>

[[tasks.autoqueue]]
name                 = "head"
version              = "0.1"                # <str>
ctor                 = "task"               # <type>
doc                  = ["This runs *after* the dependency, even though it has a higher priority"]
actions              = [{ do="log", msg="running basic" }]                   # <list[Any]>
depends_on           = ["autoqueue::auto.pre"]                               # <list[DootTaskArtifact]>
priority             = 10                                                    # <int>
print_levels         = {head="INFO", action="WARN"}                          # <Dict: {'sleep', 'action', 'build', 'execute', 'head'}>
flags                = [ "TASK" ]                                            # <TaskFlags>
inject               = []                                                    # <list[str]>

[[tasks.autoqueue]]
name                 = "unrelated"
version              = "0.1"                # <str>
ctor                 = "task"               # <type>
doc                  = ["Doesnt depend on the pre or post autoqueued tasks"] # <list[str]>
actions              = [{ do="log", msg="An Unrelated Task" }]                   # <list[Any]>

```

# TODO Backup a directory
# TODO Load and format Bibtex
# TODO Use a seeded RNG.
# TODO Compress a directory to .tar.gz and back

``` toml
[[tasks.tar]]
name                 = "compress.dir"
version              = "0.1"                # <str>
ctor                 = "task"               # <str>
mixins               = []                   # <list>               mix in additional capabilities
queue_behaviour      = "default"            # <str>                default | auto | reactive
actions              = [
                     {do="copy", from="../data", to="{data}/compress"},
                     {do="tar!", file="{data}/compress", to="{data}/data.tar.gz"},
                     {do="delete!", args=["{data}/compress"], recursive=true},
]                   # <list[Any]>

[[tasks.tar]]
name                 = "decompress.dir"
version              = "0.1"                # <str>
ctor                 = "task"               # <str>
mixins               = []                   # <list>               mix in additional capabilities
queue_behaviour      = "default"            # <str>                default | auto | reactive
actions              = [
                     {do="doot.actions.io:DecompressAction", file="data.tar.gz", to="decompressed"}
]                   # <list[Any]>


[[tasks.tar]]
name                 = "compress.file"
version              = "0.1"                # <str>
ctor                 = "task"               # <str>
mixins               = []                   # <list>               mix in additional capabilities
queue_behaviour      = "default"            # <str>                default | auto | reactive
actions              = [
                     {do="doot.actions.io:CompressAction", file="{data}/test.txt", to="./test.txt.tar.gz"}
]                   # <list[Any]>

[[tasks.tar]]
name                 = "decompress.file"
version              = "0.1"                # <str>
ctor                 = "task"               # <str>
mixins               = []                   # <list>               mix in additional capabilities
queue_behaviour      = "default"            # <str>                default | auto | reactive
actions              = [
                     {do="doot.actions.io:DecompressAction", file="test.txt.tar.gz", to="decompressed"}
]                   # <list[Any]>

```
# TODO Depend on a file

``` toml
[[tasks.simple]]
name                 = "file.deps.nop"
version              = "0.1"                                                            # <str>
ctor                 = "task"                                                           # <type>
doc                  = ["This shouldn't log 'test', because the file dep doesnt exist"] # <list[str]>
actions              = [
                     {do="log", msg="test"}
]                   # <list[Any]>
depends-on           = ["file:>{data}/not-there.txt"]                   # <list[DootTaskArtifact | pl.Path | str]>

[[tasks.simple]]
name                 = "file.deps.op"
version              = "0.1"                # <str>
ctor                 = "task"               # <type>
doc                  = ["this should run"]  # <list[str]>
actions              = [
                     {do="log", msg="test"}
]                   # <list[Any]>
depends-on           = ["file:>{data}/is-there.txt"]                   # <list[DootTaskArtifact | pl.Path | str]>


[[tasks.simple]]
name                 = "file.deps.op.indefinite"
version              = "0.1"                # <str>
ctor                 = "task"               # <type>
doc                  = ["doesnt run if file.deps.nop is defined"]  # <list[str]>
actions              = [
                     {do="log", msg="test"}
]                   # <list[Any]>
depends-on           = ["file:>{data}/*.txt"]                   # <list[DootTaskArtifact | pl.Path | str]>


[[tasks.simple]]
name                 = "_make_file"
version              = "0.1"                # <str>
ctor                 = "task"               # <type>
doc                  = ["this will create file.deps.op's file dependency"]  # <list[str]>
actions              = [
                     {do="addState", val="this is a test"},
                     {do="write!", from_="val", to="{data}/is-there.txt"}

]                   # <list[Any]>
required-for          = ["file:>{data}/is-there.txt"]                   # <list[DootTaskArtifact | pl.Path | str]>

```
# TODO Stream large xml and select portions
