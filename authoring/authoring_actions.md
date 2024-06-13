
# Authoring Actions
Actions, at heart, are functions of the form:

``` python
def an_action(spec:ActionSpec, state:dict) -> None|dict|bool|ActionResponse_e:
    return {}
```

Within this, an action author can do what they like. 
They can return entries in a dict to update the task state for later actions,
or return an `ActionResponse_e` to signify failure or to skip the rest of the task's actions.
