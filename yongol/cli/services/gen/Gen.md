## tangdown:주제

- 이 문서는 `gen` 의 `Gen` 이다

## tangdown:참조

- `core` 는 `tangdown/check` 에서 참조한다
- `expression` 는 `tangstd/expression` 에서 참조한다

## tangdown:규칙

- `directory present` 는 {value: 맥락["directory"]} 을 기준으로 하는 `expression`.`IsTrue` 쓰는 규칙이다
- `markdown extension` 는 {value: 맥락["extension"], target: ".md"} 을 기준으로 하는 `expression`.`Equals` 쓰는 규칙이다
- `not markdown` 는 {value: 맥락["extension"], target: ".md"} 을 기준으로 하는 `expression`.`NotEquals` 쓰는 규칙이다
- `diagnostics contain errors` 는 {value: 맥락["failed"]} 을 기준으로 하는 `expression`.`IsTrue` 쓰는 규칙이다

## tangdown:사안

- `package tree` 의 경우에
  1. `directory present` 는 일반 규칙이다

- `markdown package` 의 경우에
  1. `markdown extension` 는 일반 규칙이다
  2. `directory present` 는 예외 규칙이다
  3. `directory present` 면 `markdown extension` 무효다

- `single document` 의 경우에
  1. `not markdown` 는 일반 규칙이다
  2. `directory present` 는 예외 규칙이다
  3. `directory present` 면 `not markdown` 무효다

- `invalid input` 의 경우에
  1. `diagnostics contain errors` 는 일반 규칙이다

## tangdown:업무

- `Gen` 를 한다면
  1. {path: 맥락["request"]["path"]} 로 `core`.`InspectPath` 해서 {path: 맥락["path"], directory: 맥락["directory"], extension: 맥락["extension"]} 에 쓴다
  2. `package tree` 면 {path: 맥락["path"]} 로 `core`.`ScanTree` 해서 {diagnostics: 맥락["diagnostics"]} 에 쓴다
  3. `markdown package` 면 {path: 맥락["path"]} 로 `core`.`ScanPackage` 해서 {diagnostics: 맥락["diagnostics"]} 에 쓴다
  4. `single document` 면 {path: 맥락["path"]} 로 `core`.`ScanDocument` 해서 {diagnostics: 맥락["diagnostics"], document: 맥락["document"]} 에 쓴다
  5. {diagnostics: 맥락["diagnostics"]} 로 `core`.`FormatDiagnostics` 해서 {lines: 맥락["lines"], failed: 맥락["failed"]} 에 쓴다
  6. `invalid input` 면 {lines: 맥락["lines"]} 로 `core`.`RejectDiagnostics` 한다
  7. {lines: 맥락["lines"]} 로 `core`.`ReportWarnings` 한다
  8. `single document` 가 아니면 {path: 맥락["path"], directory: 맥락["directory"], out: 맥락["query"]["out"]} 로 `core`.`GeneratePackages` 한다
  9. `single document` 면 {path: 맥락["path"], document: 맥락["document"], out: 맥락["query"]["out"]} 로 `core`.`GenerateDocument` 한다
