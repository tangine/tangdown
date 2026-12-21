## tangdown:주제

- 이 문서는 `codec` 의 `Translate` 이다

## tangdown:참조

- `engine` 는 `tangdown/check` 에서 참조한다
- `expression` 는 `tangstd/expression` 에서 참조한다

## tangdown:규칙

- `directory present` 는 {value: 맥락["directory"]} 을 기준으로 하는 `expression`.`IsTrue` 쓰는 규칙이다
- `directory absent` 는 {value: 맥락["directory"]} 을 기준으로 하는 `expression`.`IsNotTrue` 쓰는 규칙이다

## tangdown:사안

- `source tree` 의 경우에
  1. `directory present` 는 일반 규칙이다

- `single source` 의 경우에
  1. `directory absent` 는 일반 규칙이다

## tangdown:업무

- `Translate` 를 한다면
  1. {path: 맥락["request"]["path"]} 로 `engine`.`InspectPath` 해서 {path: 맥락["path"], directory: 맥락["directory"]} 에 쓴다
  2. `source tree` 면 {path: 맥락["path"], to: 맥락["query"]["to"], out: 맥락["query"]["out"]} 로 `engine`.`TranslateTree` 해서 {files: 맥락["files"]} 에 쓴다
  3. `single source` 면 {path: 맥락["path"], to: 맥락["query"]["to"]} 로 `engine`.`TranslateFile` 해서 {files: 맥락["files"]} 에 쓴다
  4. {files: 맥락["files"], out: 맥락["query"]["out"]} 로 `engine`.`WriteTranslation` 한다
