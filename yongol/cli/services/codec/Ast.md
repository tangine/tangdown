## tangdown:주제

- 이 문서는 `codec` 의 `Ast` 이다

## tangdown:참조

- `engine` 는 `tangdown/check` 에서 참조한다

## tangdown:업무

- `Ast` 를 한다면
  1. {path: 맥락["request"]["path"]} 로 `engine`.`ReadExecutable` 해서 {document: 맥락["document"]} 에 쓴다
  2. {document: 맥락["document"]} 로 `engine`.`PrintAst` 한다
