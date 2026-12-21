## tango:Subject

- this document is `Translate` of `codec`

## tango:See

- see `engine` from `tango/check`
- see `expression` from `tangostd/expression`

## tango:Rules

- `directory present` uses `expression`.`IsTrue` with {value: ctx["directory"]}
- `directory absent` uses `expression`.`IsNotTrue` with {value: ctx["directory"]}

## tango:Cases

- in case of `source tree`
  1. `directory present` is a general rule

- in case of `single source`
  1. `directory absent` is a general rule

## tango:Provides

- provides `Translate`
  1. do `engine`.`InspectPath` with {path: ctx["request"]["path"]} into {path: ctx["path"], directory: ctx["directory"]}
  2. do `engine`.`TranslateTree` with {path: ctx["path"], to: ctx["query"]["to"], out: ctx["query"]["out"]} into {files: ctx["files"]} when `source tree`
  3. do `engine`.`TranslateFile` with {path: ctx["path"], to: ctx["query"]["to"]} into {files: ctx["files"]} when `single source`
  4. do `engine`.`WriteTranslation` with {files: ctx["files"], out: ctx["query"]["out"]}
