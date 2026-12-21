## tangdown:주제

- 이 문서는 `check` 의 `CheckCustom` 이다

## tangdown:참조

- `core` 는 `tangdown/check` 에서 참조한다
- `expression` 는 `tangstd/expression` 에서 참조한다

## tangdown:규칙

- `folder missing` 는 {value: 맥락["directory"]} 을 기준으로 하는 `expression`.`IsNotTrue` 쓰는 규칙이다
- `checks above zero` 는 {value: 맥락["checks"], target: 0} 을 기준으로 하는 `expression`.`IsGreaterThan` 쓰는 규칙이다

## tangdown:사안

- `invalid host path` 의 경우에
  1. `folder missing` 는 일반 규칙이다

- `invalid host functions` 의 경우에
  1. `checks above zero` 는 일반 규칙이다

## tangdown:업무

- `CheckCustom` 를 한다면
  1. {path: 맥락["request"]["path"]} 로 `core`.`InspectPath` 해서 {path: 맥락["path"], directory: 맥락["directory"]} 에 쓴다
  2. `invalid host path` 면 {path: 맥락["path"]} 로 `core`.`RejectFile` 한다
  3. {path: 맥락["path"]} 로 `core`.`ScanCustom` 해서 {diagnostics: 맥락["diagnostics"]} 에 쓴다
  4. {diagnostics: 맥락["diagnostics"]} 로 `core`.`ReportCustom` 해서 {checks: 맥락["checks"]} 에 쓴다
  5. `invalid host functions` 면 {path: 맥락["path"], checks: 맥락["checks"]} 로 `core`.`RejectCustom` 한다
