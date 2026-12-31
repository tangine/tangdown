# TANGDOWN CLI

[![version](https://img.shields.io/badge/version-v1.0.2-blue)](https://github.com/tangine/tangdown/releases)

TANGDOWN은 **판단의 근거와 실행 순서를 마크다운에 쓰는 언어**입니다. 예를 들어 “3만 원 이상이면 무료배송이지만 착불 상품은 제외한다”라는 정책에서 금액은 근거이고 착불은 예외입니다. TANGDOWN은 둘의 관계를 검사하고 실행 가능한 Go 코드를 생성합니다.

[한국어 문법 설명서](문법.md) · [실제 CLI의 번역 업무](yongol/cli/services/codec/Translate.md) · [Tangine 규칙 엔진](https://github.com/tangine/tangine)

## 주요 문법

| 질문 | 작성 위치 | 무료배송 예시 |
|---|---|---|
| 어떤 값을 읽나? | `맥락` | `맥락["amount"]`와 `맥락["collect"]` |
| 어떤 사실을 확인하나? | `## tangdown:규칙` | 금액이 기준 이상인가? 착불 상품인가? |
| 어떻게 하나의 결론을 내리나? | `## tangdown:사안` | 금액을 충족해도 착불이면 무료배송을 적용하지 않는다. |
| 결과에 따라 무엇을 하나? | `## tangdown:업무` | 무료배송 여부를 응답에 담는다. |
| 여러 사안을 다시 판단해야 하나? | `## tangdown:시스템` | 관측 → 판정 → 행동 → 종료판정을 한 틱으로 반복한다. 무료배송처럼 한 번에 정할 수 있으면 생략한다. |

### 시스템의 한 틱

틱은 시스템이 여러 사안을 한 차례 함께 평가하는 단위입니다. 정한 최대 횟수 안에서 다음 순서를 되풀이합니다.

1. **관측** 직전 틱의 판정에 따라 바깥 상태를 읽습니다.
2. **판정** 참여하는 사안을 평가합니다. 모든 사안이 직전 틱의 같은 판정 기록을 읽고 서로의 이번 결과는 보지 않습니다. 그래서 사안을 적은 순서가 결과를 바꾸지 않습니다.
3. **행동** 이번 판정에 따라 함수를 실행합니다.
4. **종료판정** 이번 판정과 행동 결과를 읽고, 종료 사안 중 하나라도 양수이면 끝냅니다.

관측과 행동은 생략할 수 있습니다. 첫 틱에서 기록이 없는 판정은 0으로 시작합니다. 한 사안 안에서 규칙끼리 서로 반박하는 순환은 틱과 다릅니다. 이 계산은 규칙 함수의 결과를 고정한 채 한 번의 판정 안에서 수렴할 때까지 반복합니다. 작성법은 [문법 설명서의 시스템 절](문법.md#8-시스템에서-여러-사안을-한-틱씩-평가하기)에 있습니다.

## 외부 모듈 재사용

Go 모듈 의존성에 등록한 다른 프로젝트의 생성 패키지를 `참조`에 전체 경로로 지정하면 사안·공개 업무·시스템을 호출할 수 있습니다. [독립 모듈 연결 예제](문법.md#독립-go-모듈의-사안업무시스템-참조)에서 제공자 재생성과 호출 방법을 설명합니다.

## 실전 예제 · 무료배송 판정

Go 모듈 루트에서 `shop` 디렉터리를 만들고 다음 내용을 `shop/Shipping.md`로 저장합니다. `amount`는 원 단위 정수이고 `collect`는 착불 여부입니다. 외부 함수는 `참조`에서 불러오고, 두 질문을 어떤 관계로 연결할지는 `사안`에서 정합니다.

```md
## tangdown:주제
- 이 문서는 `shop` 의 `Shipping` 이다

## tangdown:참조
- `비교` 는 `tangstd/expression` 에서 참조한다
- `응답` 은 `tangstd/response` 에서 참조한다

## tangdown:규칙
- `금액충족` 은 {value: 맥락["amount"], target: 30000} 을 기준으로 하는 `비교`.`IsAtLeast` 쓰는 규칙이다
- `착불상품` 은 {value: 맥락["collect"]} 을 기준으로 하는 `비교`.`IsTrue` 쓰는 규칙이다

## tangdown:사안
- `무료배송` 의 경우에
  1. `금액충족` 은 일반 규칙이다
  2. `착불상품` 은 예외 규칙이다
  3. `착불상품` 이면 `금액충족` 무효다

## tangdown:업무
- `Shipping` 을 한다면
  1. `amount` 는 필수다
  2. `collect` 는 필수다
  3. `무료배송` 이면 {free: true} 로 `응답`.`JSON` 한다
  4. `무료배송` 이 아니면 {free: false} 로 `응답`.`JSON` 한다
```

| 주문 금액 | 착불 | 무료배송 판정값 | 응답 본문 |
|---:|:---:|---:|---|
| 29,999원 | 아니요 | −1 | `{"free":false}` |
| 30,000원 | 아니요 | +1 | `{"free":true}` |
| 30,000원 | 예 | −1 | `{"free":false}` |
| 50,000원 | 예 | −1 | `{"free":false}` |

`착불상품`이 예외로 작동하는 이유는 사안의 2번에서 역할을 선언하고 3번에서 예외가 적용될 대상을 지정했기 때문입니다. 금액 기준만 바꾸려면 `금액충족`의 `target`을 수정하면 됩니다.

Go 모듈에서 `tangstd/go/pkg/expression`과 `tangweb/go/pkg/response`를 찾을 수 있는 환경에서 다음 명령을 실행하세요. 예제의 논리 경로 `tangstd/response`는 Go에서 `tangweb/go/pkg/response`로 연결됩니다.

```sh
tangdown check md shop/Shipping.md
tangdown gen shop/Shipping.md -t go -o generated
tangdown translate shop/Shipping.md --to en
```

`check`는 명세를 검사하고 `gen`은 코드를 만듭니다. 표의 응답은 생성된 `Shipping` 함수를 각 입력으로 실행한 결과입니다. `translate`로 같은 논증을 영어 문법으로 읽어도 식별자 `무료배송`과 입력 키는 유지됩니다.

## CLI 구성

[용골](https://github.com/park-jun-woo/yongol)이 [yongol/](yongol/) 명세에서 CLI를 생성합니다. [OpenCLI 계약](yongol/cli/api/opencli.yaml)에 명령과 옵션을 정의하고 [기능 목록](yongol/cli/features.yaml)으로 명령과 TANGDOWN 업무를 연결합니다.

| 업무 | 역할 |
|---|---|
| [check](yongol/cli/services/check/) | 문서, 패키지 트리 또는 Go 호스트를 검사하고 결과를 보고합니다. |
| [gen](yongol/cli/services/gen/) | 입력을 검증해 오류가 있으면 중단하고, 패키지 또는 스트림 생성 방식을 선택합니다. |
| [codec](yongol/cli/services/codec/) | 한영 문법 번역, 인코딩과 디코딩, AST 검사, 엔드포인트별 효과 조회를 담당합니다. |

형제 저장소 `tangcore`에는 언어 엔진과 문법 및 진단 참고 자료가 있습니다. 논리 경로 `tangdown/check`는 `github.com/tangine/tangcore/go/pkg/check`에 연결됩니다. 업무 판단은 이 저장소에서, 엔진 함수는 해당 패키지에서 편집합니다.

## 빌드

Go 1.27.5와 형제 모듈 `tangcore/go`를 사용해 빌드한 로컬 `yongl`이 필요합니다. `tangdown`, `tangcore`, `tangine`, `tangstd`, `tangweb` 저장소를 같은 상위 디렉터리에 둡니다.

저장소 루트에서 명세를 검사할 때 Go가 로컬 함수 패키지를 찾도록 **상위 디렉터리**에서 워크스페이스를 구성합니다. 기존 `go.work`가 있으면 `go work init` 대신 `go work use`에 같은 경로를 전달합니다.

```sh
unset GOWORK
go work init ./tangine/go ./tangstd/go ./tangcore/go ./tangcore/go/pkg/gen/testdata/funcsmod
cd tangdown
```

이제 `tangdown` 저장소에서 실행합니다. 생성 과정에서 산출물 디렉터리를 교체합니다. 생성된 모듈을 빌드하는 명령에만 `GOWORK=off`를 적용합니다.

```sh
yongl check yongol
yongl gen yongol artifacts
(cd artifacts/backend && GOWORK=off go build -o ../tangdown ./cmd/tangdown)
./artifacts/tangdown --help
./artifacts/tangdown check md yongol/cli/services
```

`../tangcore/go`의 Go 통합 시험은 `artifacts/tangdown`를 직접 실행하므로 CLI를 먼저 빌드합니다.

## 예제

```sh
tangdown check md policy.md
tangdown check custom ./internal
tangdown gen policy.md -t go -o generated
tangdown translate policy.md --to ko
tangdown translate 정책.md --to en -o policy.en.md
tangdown translate yongol/cli/services --to ko -o services-ko
tangdown encode policy.md -o policy.geul
tangdown decode policy.geul --locale ko
tangdown ast policy.geul
tangdown effects policy.geul endpoint
```

`tangdown translate`는 각 파일의 언어를 자동으로 감지해 TANGDOWN 문법만 바꿉니다. 식별자, 문자열 값, 일반 설명, 코드 예제는 그대로 둡니다. 문법의 띄어쓰기, 조사, 숫자 표기는 정규화될 수 있습니다. 변환한 마크다운을 다시 파싱해 원문과 구문 트리가 같은지 확인합니다. TANGEUL 스트림을 만들지 않습니다.

단일 `.md` 파일은 기본적으로 표준 출력에 표시합니다. `-o`를 지정하면 새 파일로 저장합니다. 디렉터리는 입력 트리 밖에 있는 새 디렉터리를 `-o`로 지정하세요. 하위 경로를 보존하며 모든 `.md` 파일을 TANGDOWN 문서로 처리합니다. 기존 파일과 디렉터리는 덮어쓰지 않습니다.

Go 생성기는 마크다운, 디렉터리, 스트림을 입력으로 받습니다. `provides` 본문에 `do` 단계가 있는 문서는 아직 스트림 형식으로 인코딩할 수 없습니다.

> [!IMPORTANT]
> **애플리케이션이 답해야 할 질문부터 정하세요.** 예를 들어 “이 파일은 규칙을 하나라도 위반하는가?”를 상위 사안으로 삼을 수 있습니다. 독립된 이유마다 하위 사안을 두고 반박과 예외는 해당 사안에 명시합니다.
>
> 반복문이나 콜백, 새 문법을 추가하기 전에 기존 사안을 조합해 답할 수 있는지 살펴보세요. 업무가 각 항목에 대해 동작을 수행할 때는 `for each`를 사용합니다.

## 기여자

[박준우](https://github.com/park-jun-woo)가 설계와 개발을 이끌고 [OpenAI Codex](https://github.com/codex)와 Claude가 구현 및 문서 작성에 참여했습니다.

## 라이선스

MITNC-1.1. [LICENSE](LICENSE)와 [NOTICE](NOTICE)를 참조하세요.

## 추상 사안

공통 업무에서 사용하는 판단을 소비자가 정의하게 할 수 있습니다. Cases 절에 `` - define the case of `SubmissionPassed` ``을 작성합니다. 소비자는 같은 패키지에 같은 이름의 일반 사안을 하나 제공합니다. 두 문서를 합친 마크다운 패키지를 검사하고 생성합니다. 구현이 없거나 중복되면 생성을 중단합니다.

한국어 표기는 다음과 같습니다.

```md
## tangdown:사안
- `제출 통과` 의 경우를 정하라
```

용골 템플릿은 소비자 저장소에서 `yongl check yongol`과 `yongl gen yongol artifacts`를 실행하세요. 두 소스 트리와 Go import를 함께 해석합니다. GEUL 바이너리 형식에는 아직 추상 사안을 인코딩하는 문법이 없습니다.
