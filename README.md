# TANGO CLI

[Yongol](https://github.com/park-jun-woo/yongol) generates the CLI from [yongol/](yongol/). The [OpenCLI contract](yongol/cli/api/opencli.yaml) defines commands and options. [Features](yongol/cli/features.yaml) connect those commands to TANGO workflows.

| Workflow | Responsibilities |
|---|---|
| [check](yongol/cli/services/check/) | Select document, package tree or Go host validation and report findings |
| [gen](yongol/cli/services/gen/) | Validate the input, stop on errors and choose package or stream generation |
| [codec](yongol/cli/services/codec/) | Encode, decode, inspect the AST and list endpoint effects |

The sibling `tangocore` repository contains the language engines, grammar and diagnostic references. The logical import `tango/check` binds to `github.com/toulminhq/tangocore/go/pkg/check`. Edit workflow decisions here and engine functions in that package.

## Build

Use a local `yongl` built with the sibling `tangocore/go` module. From this repository, run the following commands. Generation replaces the artifacts directory.

```sh
yongl check yongol
yongl gen yongol artifacts
(cd artifacts/backend && GOWORK=off go build -o ../tango ./cmd/tango)
./artifacts/tango --help
./artifacts/tango check md yongol/cli/services
```

Build the CLI before running the Go integration tests in `../tangocore/go`. They execute `artifacts/tango` directly.

## Examples

```sh
tango check md policy.md
tango check custom ./internal
tango gen policy.md -t go -o generated
tango encode policy.md -o policy.geul
tango decode policy.geul --locale ko
tango ast policy.geul
tango effects policy.geul endpoint
```

The Go generator accepts Markdown, directories and streams. Encoding a document containing a `do` step in a `provides` body is still unsupported by the stream format.

> [!IMPORTANT]
> **Start with the question the application must answer.** For example, “Does this file violate any rule?” can be a parent case. Give each independent reason its own child case and express rebuttals and exceptions where they apply.
>
> Before adding a loop, a callback, or new syntax, check whether composing existing cases answers the question. Use `for each` when the workflow needs to act on each item.

## Contributors

[Park Jun Woo](https://github.com/park-jun-woo) leads design and development. [OpenAI Codex](https://github.com/codex) and Claude contributed to the implementation and documentation.

## License

MIT. See [LICENSE](LICENSE) and [NOTICE](NOTICE).

## Abstract cases

A shared workflow can require a decision from a consumer. Write `` - define the case of `SubmissionPassed` `` in the Cases section. The consumer supplies one ordinary case with the same name in the same package. Check and generate the combined Markdown package. Missing or duplicate implementations block generation.

The Korean form is shown below.

```md
## tango:사안
- `제출 통과` 의 경우를 정하라
```

For a Yongol template, run `yongl check yongol` and `yongl gen yongol artifacts` from the consumer checkout so the two source trees and their Go imports are resolved together. The binary GEUL format currently has no encoding for an abstract case.
