# Repository guide

Project facts for `abuzucom/1a2n-set-data-recorder`. `AGENTS.md` holds the policy.

## Repository Orientation

### Commands

- No Go module, application source, test suite, or build tooling exists yet.
- Do not invent setup, build, test, lint, or run commands before the Go module
  and project tooling exist.
- Once a module exists, use its documented commands. Validate Go changes with
  `go test ./...` and `go vet ./...` when applicable.

### Do Not Touch

- `.env` contains environment-specific secrets and remains untracked.
- Do not modify `.gitignore` or add tooling configuration unless the active
  request requires it.

### Architecture

- The planned product is a local Go web server using Gin.
- The server records set data and interfaces with CDJ devices over a local
  network.
- Pro DJ Link client: `go.evanpurkhiser.com/prolink` and related packages.
- Web framework: `github.com/gin-gonic/gin`.
- WebSockets: `github.com/gorilla/websocket`.
- JSON: Go's `encoding/json` package.
- Time: Go's `time` package in UTC, with optional offset and drift helpers.
- Logging storage: JSON Lines (JSONL) files.
- The frontend consists of separately built static JavaScript or TypeScript,
  HTML, and CSS assets served by the Go server.

### API And Network Safety

- Bind and validate every Gin request explicitly. Reject invalid values before
  use.
- Use request contexts for outbound local-network calls. Set bounded timeouts.
- Sanitize data before logging. Do not log credentials, tokens, or personal
  data.
- Validate user-controlled paths by resolving them and confirming that they
  remain under the intended root directory.

### Adoption Status

This integration copies the upstream instruction policy, synchronized tool
copies, checkers, hooks, tests, lifecycle settings, pre-commit configuration,
and pinned CI workflows from upstream commit
`64bc55e17905720e9c6ba505326c49f802371cfb`.

`PyYAML==6.0.3` provides YAML parsing for Rules 11 and 12. The local drift
record identifies repository-specific differences. Run the approved checks to
verify this adoption before claiming enforcement.




<!-- Per-repo orientation.
     Uncomment required sections.
     Fill each selected section.
     Delete unused sections.
     Place filled sections after "Non-negotiable".
     Put Commands and Do not touch first.

## Commands
install
test all
single test
lint+typecheck
build
dev server

## Do not touch
List generated, vendored, and frozen paths.
List files requiring an explicit active-human request.

## Architecture
Describe the stack.
Map layers to paths.
List entry points.
Define the public API surface under rules 5-6.

## Gotchas
Record environment quirks, version pins, and required services.
Add entries as evidence emerges.

## Read before touching
area: docs path

## Handoff
Record current status and next steps.
Pair each entry with a verification method.
See plan/HANDOFF.md.example.

## Security
Record the vulnerability reporting contact and process.
See SECURITY.md.example.
-->
