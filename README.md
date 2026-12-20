# parsarazor/.github

Shared defaults for all of [@parsarazor](https://github.com/parsarazor)'s repositories.

- **Community defaults:** the PR template, issue forms and `SECURITY.md` here apply to every public repo that doesn't have its own.
- **Reusable workflows:** one CI per language, so each repo only needs a short caller. Pin callers to `@v1`; breaking changes get a new major tag.

| Workflow | Runs |
| --- | --- |
| [`go-ci.yml`](.github/workflows/go-ci.yml) | build, vet, gofmt, `go test -race`, golangci-lint (only issues introduced by the change), govulncheck |
| [`c-ci.yml`](.github/workflows/c-ci.yml) | your build and test commands on gcc and clang (put ASan/UBSan in the test target) |
| [`node-ci.yml`](.github/workflows/node-ci.yml) | install from the lockfile, then the `lint`, `typecheck`, `test`, `build` scripts that exist |
| [`zig-ci.yml`](.github/workflows/zig-ci.yml) | `zig fmt --check`, `zig build`, `zig build test` (version from `build.zig.zon`) |
| [`lint.yml`](.github/workflows/lint.yml) | actionlint and zizmor on workflows, hadolint on the Dockerfile, optional typos |

## Callers

Save as `.github/workflows/ci.yml` in the project:

```yaml
name: CI

on:
  push:
    branches: [main]
  pull_request:

permissions:
  contents: read
  pull-requests: read

jobs:
  go:
    uses: parsarazor/.github/.github/workflows/go-ci.yml@v1
  lint:
    uses: parsarazor/.github/.github/workflows/lint.yml@v1
```

Swap `go-ci.yml` for `c-ci.yml`, `node-ci.yml` or `zig-ci.yml`. Inputs (with defaults) are listed at the top of each workflow, for example:

```yaml
jobs:
  c:
    uses: parsarazor/.github/.github/workflows/c-ci.yml@v1
    with:
      build-command: make all
      test-command: make test
      compilers: '["gcc", "clang"]'
```

If branch protection requires status checks, the check names are `<caller job> / <reusable job>`, for example `go / build, vet, fmt, test`.
