## tango:Subject

- this document is `Encode` of `codec`

## tango:See

- see `engine` from `tango/check`

## tango:Provides

- provides `Encode`
  1. do `engine`.`EncodeSurface` with {path: ctx["request"]["path"]} into {document: ctx["document"]}
  2. do `engine`.`SaveDocument` with {document: ctx["document"], path: ctx["request"]["path"], out: ctx["query"]["out"]}
