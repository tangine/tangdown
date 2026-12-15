## tango:Subject

- this document is `Ast` of `codec`

## tango:See

- see `engine` from `tango/check`

## tango:Provides

- provides `Ast`
  1. do `engine`.`ReadExecutable` with {path: ctx["request"]["path"]} into {document: ctx["document"]}
  2. do `engine`.`PrintAst` with {document: ctx["document"]}
