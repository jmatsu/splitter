# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

`splitter` is a Go CLI (urfave/cli v3) that deploys mobile app binaries (apk/aab/ipa) to distribution services: DeployGate, Firebase App Distribution, TestFlight (via `xcrun altool`), the local file system, and user-defined "custom services" declared in the config file. The goal is "Mobile App Deployment as Code": deployments are named in `splitter.yml` and run with `splitter deploy -n <name> -f <file>`.

## Commands

CI (`.github/workflows/build-and-test.yml`) runs exactly these; match them before finishing a change:

```shell
go build -v ./...
go test -v ./...
go mod tidy && go fmt ./... && git diff --exit-code --stat   # format check
golangci-lint run                                             # config: .golangci.yml (v2)
goreleaser check                                              # if .goreleaser.yaml changes
```

- Single test: `go test ./service -run Test_DeployGateUploadAppRequest_toForm -v`
- Skip the e2e suite: `go test -short ./...` — `tests/e2e_test.go`'s `TestMain` builds the binary with `go build` before running, which `-short` skips.
- Run locally: `go run . --log-level debug deploy -n <name> -f examples/io.github.jmatsu.splitter.example.apk` (config is `splitter.yml`/`splitter.yaml` in cwd, or `--config`).
- Real-service integration tests only run in `.github/workflows/integration-test.yml` with repository secrets; e2e tests cover only credential-free paths (local, custom service against `httptest`).

## Architecture

Layering is strictly `main.go → command → task → service → internal/*`:

- **`command/`** — one urfave/cli command per file. Defines flags (flag names as package consts shared between definition and action) and maps flags into a `config.*Config` plus a request-builder callback. `command/deploy.go` is the config-based entry: it resolves a deployment from the global config and switches on `ServiceName` to the matching task; anything not a built-in service name is a custom service.
- **`task/`** — `DeployToXxx(ctx, deploymentName, conf, filePath, builder)` orchestrates: validate config → build provider → `provider.Deploy` → `Formatter` (pretty table / markdown / raw via `--format`) → `Dumper` writes `<dist-dir>/<run-name>/<name>.json`. Each task file owns the go-pretty table builder for its service.
- **`service/`** — one provider per service (`XxxProvider`, `XxxDeployRequest` with setters, upload/HTTP details in `*_upload.go`). Every result implements `DeployResult` (`ValueResponse`, `RawJsonResponse`, `NormalizedResponse`). `NormalizedResult` is the service-agnostic `app`/`release` section of the dumped JSON; all fields are nullable pointers (`nullable()`), and the dumped schema is documented in README — keep them in sync.
- **`internal/config/`** — `GlobalConfig` is a process-wide singleton (`LoadGlobalConfig`, `CurrentConfig()`, `SetGlobalXxx` from root flag handlers in `main.go`). Built-in service names are constants in `global_config.go`; adding a service means touching those constants, the `configure`/`AddDeployment` switches, `command/deploy.go`, a new `command`/`task`/`service` trio, and `splitter.document.yml`. Per-service configs are YAML-tagged structs with `Validate()`. String values prefixed `format:` are expanded with `os.ExpandEnv` (`evaluator.go`). Env vars for global options use `config.ToEnvName` (`SPLITTER_` prefix).
- **`internal/`** leaf packages (`net` HTTP client, `exec` command runner/altool, `logger` zerolog, `util`) must not import other packages of this repo (`internal/README.md`). Build metadata (`internal.Version/Commit/Timestamp`) is injected by goreleaser ldflags.

## Testing conventions

- Service tests use `service/testing_test.go`'s `newTestServer`, an `httptest` server that records requests (method, path, headers, multipart form values/files) for assertions; providers are pointed at it instead of real endpoints.
- Errors are wrapped with `github.com/pkg/errors` (`errors.Wrap`) throughout.
