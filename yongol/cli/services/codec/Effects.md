## tango:Subject

- this document is `Effects` of `codec`

## tango:See

- see `engine` from `tango/check`

## tango:Provides

- provides `Effects`
  1. do `engine`.`EffectTarget` with {path: ctx["request"]["path"], endpoint: ctx["request"]["endpoint"], dir: ctx["query"]["dir"]} into {target: ctx["target"]}
  2. do `engine`.`PrintEffects` with {target: ctx["target"]}
