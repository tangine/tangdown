# TANGO CLI

[용골](https://github.com/park-jun-woo/yongol)이 [yongol/](yongol/) 명세에서 CLI를 생성합니다. [OpenCLI 계약](yongol/cli/api/opencli.yaml)에 명령과 옵션을 정의하고 [기능 목록](yongol/cli/features.yaml)으로 명령과 TANGO 업무를 연결합니다.

| 업무 | 역할 |
|---|---|
| [check](yongol/cli/services/check/) | 문서, 패키지 트리 또는 Go 호스트를 검사하고 결과를 보고합니다. |
| [gen](yongol/cli/services/gen/) | 입력을 검증해 오류가 있으면 중단하고, 패키지 또는 스트림 생성 방식을 선택합니다. |
| [codec](yongol/cli/services/codec/) | 한영 문법 번역, 인코딩과 디코딩, AST 검사, 엔드포인트별 효과 조회를 담당합니다. |

형제 저장소 `tangocore`에는 언어 엔진과 문법 및 진단 참고 자료가 있습니다. 논리 경로 `tango/check`는 `github.com/toulminhq/tangocore/go/pkg/check`에 연결됩니다. 업무 판단은 이 저장소에서, 엔진 함수는 해당 패키지에서 편집합니다.

## 빌드

형제 모듈 `tangocore/go`를 사용해 빌드한 로컬 `yongl`로 이 저장소에서 다음 명령을 실행합니다. 생성 과정에서 산출물 디렉터리를 교체합니다.

```sh
yongl check yongol
yongl gen yongol artifacts
(cd artifacts/backend && GOWORK=off go build -o ../tango ./cmd/tango)
./artifacts/tango --help
./artifacts/tango check md yongol/cli/services
```

`../tangocore/go`의 Go 통합 시험은 `artifacts/tango`를 직접 실행하므로 CLI를 먼저 빌드합니다.

## 예제

```sh
tango check md policy.md
tango check custom ./internal
tango gen policy.md -t go -o generated
tango translate policy.md --to ko
tango translate 정책.md --to en -o policy.en.md
tango translate yongol/cli/services --to ko -o services-ko
tango encode policy.md -o policy.geul
tango decode policy.geul --locale ko
tango ast policy.geul
tango effects policy.geul endpoint
```

`tango translate`는 각 파일의 언어를 자동으로 감지해 TANGO 문법만 바꿉니다. 식별자, 문자열 값, 일반 설명, 코드 예제는 그대로 둡니다. 문법의 띄어쓰기, 조사, 숫자 표기는 정규화될 수 있습니다. 변환한 마크다운을 다시 파싱해 원문과 구문 트리가 같은지 확인합니다. TANGEUL 스트림을 만들지 않습니다.

단일 `.md` 파일은 기본적으로 표준 출력에 표시합니다. `-o`를 지정하면 새 파일로 저장합니다. 디렉터리는 입력 트리 밖에 있는 새 디렉터리를 `-o`로 지정하세요. 하위 경로를 보존하며 모든 `.md` 파일을 TANGO 문서로 처리합니다. 기존 파일과 디렉터리는 덮어쓰지 않습니다.

Go 생성기는 마크다운, 디렉터리, 스트림을 입력으로 받습니다. `provides` 본문에 `do` 단계가 있는 문서는 아직 스트림 형식으로 인코딩할 수 없습니다.

> [!IMPORTANT]
> **애플리케이션이 답해야 할 질문부터 정하세요.** 예를 들어 “이 파일은 규칙을 하나라도 위반하는가?”를 상위 사안으로 삼을 수 있습니다. 독립된 이유마다 하위 사안을 두고 반박과 예외는 해당 사안에 명시합니다.
>
> 반복문이나 콜백, 새 문법을 추가하기 전에 기존 사안을 조합해 답할 수 있는지 살펴보세요. 업무가 각 항목에 대해 동작을 수행할 때는 `for each`를 사용합니다.

## 기여자

[박준우](https://github.com/park-jun-woo)가 설계와 개발을 이끌고 [OpenAI Codex](https://github.com/codex)와 Claude가 구현 및 문서 작성에 참여했습니다.

## 라이선스

MIT. [LICENSE](LICENSE)와 [NOTICE](NOTICE)를 참조하세요.

## 추상 사안

공통 업무에서 사용하는 판단을 소비자가 정의하게 할 수 있습니다. Cases 절에 `` - define the case of `SubmissionPassed` ``을 작성합니다. 소비자는 같은 패키지에 같은 이름의 일반 사안을 하나 제공합니다. 두 문서를 합친 마크다운 패키지를 검사하고 생성합니다. 구현이 없거나 중복되면 생성을 중단합니다.

한국어 표기는 다음과 같습니다.

```md
## tango:사안
- `제출 통과` 의 경우를 정하라
```

용골 템플릿은 소비자 저장소에서 `yongl check yongol`과 `yongl gen yongol artifacts`를 실행하세요. 두 소스 트리와 Go import를 함께 해석합니다. GEUL 바이너리 형식에는 아직 추상 사안을 인코딩하는 문법이 없습니다.
