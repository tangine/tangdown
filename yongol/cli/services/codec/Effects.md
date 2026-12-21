## tangdown:주제

- 이 문서는 `codec` 의 `Effects` 이다

## tangdown:참조

- `engine` 는 `tangdown/check` 에서 참조한다

## tangdown:업무

- `Effects` 를 한다면
  1. {path: 맥락["request"]["path"], endpoint: 맥락["request"]["endpoint"], dir: 맥락["query"]["dir"]} 로 `engine`.`EffectTarget` 해서 {target: 맥락["target"]} 에 쓴다
  2. {target: 맥락["target"]} 로 `engine`.`PrintEffects` 한다
