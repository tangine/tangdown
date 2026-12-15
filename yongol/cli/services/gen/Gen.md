## tango:Subject

- this document is `Gen` of `gen`

## tango:See

- see `core` from `tango/check`
- see `expression` from `tangostd/expression`

## tango:Rules

- `directory present` uses `expression`.`IsTrue` with {value: ctx["directory"]}
- `markdown extension` uses `expression`.`Equals` with {value: ctx["extension"], target: ".md"}
- `not markdown` uses `expression`.`NotEquals` with {value: ctx["extension"], target: ".md"}
- `diagnostics contain errors` uses `expression`.`IsTrue` with {value: ctx["failed"]}

## tango:Cases

- in case of `package tree`
  1. `directory present` is a general rule

- in case of `markdown package`
  1. `markdown extension` is a general rule
  2. `directory present` is an except rule
  3. don't `markdown extension` when `directory present`

- in case of `single document`
  1. `not markdown` is a general rule
  2. `directory present` is an except rule
  3. don't `not markdown` when `directory present`

- in case of `invalid input`
  1. `diagnostics contain errors` is a general rule

- in case of `generate packages`
  1. `directory present` is a general rule
  2. `markdown extension` is a general rule

## tango:Provides

- provides `Gen`
  1. do `core`.`InspectPath` with {path: ctx["request"]["path"]} into {path: ctx["path"], directory: ctx["directory"], extension: ctx["extension"]}
  2. do `core`.`ScanTree` with {path: ctx["path"]} into {diagnostics: ctx["diagnostics"]} when `package tree`
  3. do `core`.`ScanPackage` with {path: ctx["path"]} into {diagnostics: ctx["diagnostics"]} when `markdown package`
  4. do `core`.`ScanDocument` with {path: ctx["path"]} into {diagnostics: ctx["diagnostics"], document: ctx["document"]} when `single document`
  5. do `core`.`FormatDiagnostics` with {diagnostics: ctx["diagnostics"]} into {lines: ctx["lines"], failed: ctx["failed"]}
  6. do `core`.`RejectDiagnostics` with {lines: ctx["lines"]} when `invalid input`
  7. do `core`.`ReportWarnings` with {lines: ctx["lines"]}
  8. do `core`.`GeneratePackages` with {path: ctx["path"], directory: ctx["directory"], out: ctx["query"]["out"]} when `generate packages`
  9. do `core`.`GenerateDocument` with {path: ctx["path"], document: ctx["document"], out: ctx["query"]["out"]} when `single document`
