## tango:Subject

- this document is `Decode` of `codec`

## tango:See

- see `engine` from `tango/check`

## tango:Provides

- provides `Decode`
  1. do `engine`.`ReadExecutable` with {path: ctx["request"]["path"]} into {document: ctx["document"]}
  2. do `engine`.`RenderDocument` with {document: ctx["document"], locale: ctx["query"]["locale"]} into {text: ctx["text"]}
  3. do `engine`.`WriteSurface` with {text: ctx["text"], out: ctx["query"]["out"]}
