## tangdown:주제

- 이 문서는 `check` 의 `CheckMd` 이다

## tangdown:참조

- `core` 는 `tangdown/check` 에서 참조한다
- `expression` 는 `tangstd/expression` 에서 참조한다

## tangdown:규칙

- `directory present` 는 {value: 맥락["directory"]} 을 기준으로 하는 `expression`.`IsTrue` 쓰는 규칙이다
- `directory absent` 는 {value: 맥락["directory"]} 을 기준으로 하는 `expression`.`IsNotTrue` 쓰는 규칙이다
- `document errors` 는 {value: 맥락["failed"]} 을 기준으로 하는 `expression`.`IsTrue` 쓰는 규칙이다

## tangdown:사안

- `package tree` 의 경우에
  1. `directory present` 는 일반 규칙이다

- `single document` 의 경우에
  1. `directory absent` 는 일반 규칙이다

- `invalid documents` 의 경우에
  1. `document errors` 는 일반 규칙이다

## tangdown:업무

- `CheckMd` 를 한다면
  1. {path: 맥락["request"]["path"]} 로 `core`.`InspectPath` 해서 {path: 맥락["path"], directory: 맥락["directory"]} 에 쓴다
  2. `package tree` 면 {path: 맥락["path"]} 로 `core`.`ScanTree` 해서 {diagnostics: 맥락["diagnostics"]} 에 쓴다
  3. `single document` 면 {path: 맥락["path"]} 로 `core`.`ScanDocument` 해서 {diagnostics: 맥락["diagnostics"]} 에 쓴다
  4. {diagnostics: 맥락["diagnostics"]} 로 `core`.`FormatDiagnostics` 해서 {lines: 맥락["lines"], failed: 맥락["failed"]} 에 쓴다
  5. `invalid documents` 면 {lines: 맥락["lines"]} 로 `core`.`RejectDiagnostics` 한다
  6. {lines: 맥락["lines"], message: "ok"} 로 `core`.`ReportWarnings` 한다
