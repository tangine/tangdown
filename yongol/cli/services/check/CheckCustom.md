## tango:Subject

- this document is `CheckCustom` of `check`

## tango:See

- see `core` from `tango/check`
- see `expression` from `tangostd/expression`

## tango:Rules

- `folder missing` uses `expression`.`IsNotTrue` with {value: ctx["directory"]}
- `checks above zero` uses `expression`.`IsGreaterThan` with {value: ctx["checks"], target: 0}

## tango:Cases

- in case of `invalid host path`
  1. `folder missing` is a general rule

- in case of `invalid host functions`
  1. `checks above zero` is a general rule

## tango:Provides

- provides `CheckCustom`
  1. do `core`.`InspectPath` with {path: ctx["request"]["path"]} into {path: ctx["path"], directory: ctx["directory"]}
  2. do `core`.`RejectFile` with {path: ctx["path"]} when `invalid host path`
  3. do `core`.`ScanCustom` with {path: ctx["path"]} into {diagnostics: ctx["diagnostics"]}
  4. do `core`.`ReportCustom` with {diagnostics: ctx["diagnostics"]} into {checks: ctx["checks"]}
  5. do `core`.`RejectCustom` with {path: ctx["path"], checks: ctx["checks"]} when `invalid host functions`
