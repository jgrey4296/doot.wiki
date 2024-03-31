# Lets Talk About State
as actions are of the form `def action(spec, state):...`, you can spend a lot of time
trying to get a value from the spec, then the state, and if its missing entirely using a default.
Enter `DootKey`.  

`DootKey` is a utility to define a key value that may exist in the spec, or the state, the CLI args, or the Location store,
and if it does, retrieves it. Additionally, DootKey's can cast a retrieved value to a type, and provide a fallback value to use otherwise.
`DootKey` can also be used as a decorator, to add retrieved values to the action's arglist.


## DootKey's retrieval logic

## DootKeys as constants

## DootKeys as decorators
