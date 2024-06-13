
# Doot's Architecture.


## Initialisation
Before anything happens, `Doot.setup` is called, to load any config data which effects anything else.
This loads constants, aliases, locations, and updates the python runtime import path.
see `doot.__init__`.

## The Overlord
The `DootOverlord` is takes config data, and loads plugins, then commands, then tasks, parses command line args, 
and calls whichever command has been selected.

## Commands
Commands are implementations of `Command_i`.
The core of this is a `__call__` method, passed (all loaded) `tasks` and (all loaded) `plugins` arguments.
This, combindined with the global `doot.args` value, provide all information needed to run a command.

# Running Tasks: The Tracker, and The Runner
Running tasks is divided into two components, a task tracker, and a task runner.

### The Tracker

### The Runner
