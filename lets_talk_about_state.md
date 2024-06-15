# Lets Talk About State
As actions are of the form `def action(spec, state):...`, you can spend a lot of time
trying to get a value from the spec, the state, and cli args, and if its missing entirely using a default.
Enter `DootKey`.  

`DootKey` is a utility class to define a key value that *may* exist in the spec, or the state, the CLI args, or the Location store,
and if it does, retrieves it. Additionally, DootKey's can cast a retrieved value to a type, and provide a fallback value to use otherwise.
`DootKey` can also be used as a decorator, to add retrieved values to the action's arglist.


## DootKey's retrieval logic
Mainly uses the first value to be retrived from, in order:
- The `ActionSpec`
- The State
- The Locations store

## DootKeys as decorators

``` python
from doot.structs import DootKey

@DootKey.dec.expands("name")
def my_action(spec, state, name:str):
    # Use name as you would normally here.
    return {}

@DootKey.dec.paths("file")
def my_file_action(spec, state, _fpath:pl.Path):
    # An underscore prefix allows the variable to be named different
    # from the key
    return {}

@DootKey.dec.types("library", hint={"type": None|list, "on_fail": [1,2,3,4]})
@DootKey.dec.paths("lib_file")
def my_lib_action(spec, state, library, lib_file):
    # Multiple keys are retrieved,
    # if `library` isn't found, the default is.
    # if `library` is not a list, the action errors.
    return {}

```

## Paths are expanded to absolute when they go through DootLocations

``` python

@DootKey.kwrap.paths("path1")
@DootKey.kwrap.types("path2") # Assuming it types to a path
def an_action(spec, state, _expanded_path, raw_path):
    pass

```
## Using type! to check state
Check the state of an action to ensure consistency.

``` toml
{ do="type!", {statekey}="typestr" }
```

## Passing State between tasks: PostBoxes
State is internal to tasks by default.
To allow passing of results between tasks, there are *PostBoxes* (in `doot.actions.postbox`).
They are aliased as the actions `post.put` and `post.get`.

Essentially Postboxes are persistent pigeonholes that can be indexed by task names.
To add finer granularity, the last value after a root marker (ie: a space),
can be a subbox.
Thus:

> simple::task..a                : Refers to the postbox of 'simple::task', subbox 'a'.
> format::lib.bibtexs..finished  : Refers to 'format::lib.bibtexs', subbox 'finished'

Each subbox is a `list`, values are appended to the list, and iterables are concatenated.
Thus:

> post.put  simple::task..a = [1,2,3]
> post.put  simple::task..a = [4,5,6]
> post.put  simple::task..a = 7
> Result: [1,2,3,4,5,6,7]

As toml, the actual syntax is:
```toml
[[tasks.demonstration]]
name     = "postboxes"
word     = "boo"
wordlist = ["hello", "world"]
numlist  = [1,2,3,4]
actions  = [
    # This adds the expansions of the 'statevalN's to the current task's default subbox: '-'
    # So: demonstration::postboxes..- = ["boo", 1,2,3,4]
    { do="post.put", args=["word", "numlist"] },
    
    # This adds to an *implicit* box corresponding to the current task, with an explicit subbox:
    # So: demonstration::postboxes..a = ["hello", "world", 1,2,3,4]
    { do="post.put", a=["{wordlist}", "{numlist}"] },
    
    # This adds an expansion value to an explicit box and subbox:
    # So: simple::task..a = ["boo"]
    { do="post.put", "simple::task..a"="{word}" },
    
    # This adds multiple expansions to the same explicit box and subbox:
    # So: simple::task..a = ["boo", "boo", "boo"]
    { do="post.put", "simple::task..a"=["{word}", "{word}", "{word}"] },
    
]
```

To *retrieve* data from a postbox:
```toml
[[tasks.demonstration]]
name = "retrieval"
actions = [
    # Updates state['val1'] = ["boo", 1,2,3,4]
    { do="post.get", val1="demonstration::postboxes..-" } ,
    
    # Updates state['val2'] = ["hello", "world", 1,2,3,4]
    # and state['val3'] = ["boo"]
    { do="post.get", val2="demonstration::postboxes..a", val3="simple::task..a" },
]

```
