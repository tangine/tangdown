## tango:Subject

- this document is `CheckMd` of `check`

## tango:See

- see `core` from `tango/check`
- see `expression` from `tangostd/expression`

## tango:Rules

- `directory present` uses `expression`.`IsTrue` with {value: ctx["directory"]}
- `directory absent` uses `expression`.`IsNotTrue` with {value: ctx["directory"]}
- `document errors` uses `expression`.`IsTrue` with {value: ctx["failed"]}

## tango:Cases

- in case of `package tree`
  1. `directory present` is a general rule

- in case of `single document`
  1. `directory absent` is a general rule

- in case of `invalid documents`
  1. `document errors` is a general rule

## tango:Provides

- provides `CheckMd`
  1. do `core`.`InspectPath` with {path: ctx["request"]["path"]} into {path: ctx["path"], directory: ctx["directory"]}
  2. do `core`.`ScanTree` with {path: ctx["path"]} into {diagnostics: ctx["diagnostics"]} when `package tree`
  3. do `core`.`ScanDocument` with {path: ctx["path"]} into {diagnostics: ctx["diagnostics"]} when `single document`
  4. do `core`.`FormatDiagnostics` with {diagnostics: ctx["diagnostics"]} into {lines: ctx["lines"], failed: ctx["failed"]}
  5. do `core`.`RejectDiagnostics` with {lines: ctx["lines"]} when `invalid documents`
  6. do `core`.`ReportWarnings` with {lines: ctx["lines"], message: "ok"}
