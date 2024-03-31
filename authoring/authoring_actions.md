
# Authoring Actions
Actions, at heart, are functions of the form:

``` python
def an_action(spec:DootActionSpec, state:dict) -> None|dict|bool|ActionResponseEnum:
    return {}
```

Within this, an action author can do what they like. 
They can return entries in a dict to update the task state for later actions,
or return an `ActionResponseEnum` to signify failure or to skip the rest of the task's actions.
