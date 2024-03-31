
# Doot's Architecture.


## Initialisation
Before anything happens, `Doot.setup` is called, to load any config data which effects anything else.
This loads constants, aliases, locations, and updates the python runtime import path.
see `doot.__init__`.

## The Overlord
The `DootOverlord` is takes config data, and loads plugins, then commands, then tasks, parses command line args, 
and calls whichever command has been selected.

## Commands

## Running Tasks: The Tracker, and The Runner

### The Tracker

### The Runner
