![doot](https://github.com/jgrey4296/doot/assets/5943270/170a5631-6175-4d92-8d66-e26aa2c2e472)

# Doot Documentation

Look at [[Examples|examples]] for the basic structure of task definitions. 

[[Authoring Tasks|authoring_tasks]] talks about the process of writing tasks. 
[[Authoring Actions|authoring_actions]] talks about how to write your own python actions. 
While [[doot.toml|the-doot-toml]] and [[tasks.toml|tasks-toml]] detail how to specify things in toml .

[[Extending|extending_doot]] talks about adding plugins. 

[[Architecture|core-architecture]] details the code structure. 
[[Keys Guide|keys-reference]] is about using toml strings as variables into task state. 
[[Locations Guide|locs-reference]] is about translating toml strings to paths for actions to use. 

[[Actions Reference|action-reference]] [[Mixins Reference|mixin-reference]], and [[Plugins Reference|plugin-reference]] got over the core library you use.

[[FAQ|faq]].

See Also:
[[The TOML Spec|https://toml.io/en/]]. 
[[JGDV's ChainGuard|https://github.com/jgrey4296/jgdv]] for the structure I use to access toml somewhat safely. 
[[Dootle|https://github.com/jgrey4296/dootle]] for extensions of doot that don't need to be in the core library. 
And [[Corana|https://github.com/jgrey4296/corana]] for a library to use doot for ETLS tasks. 
