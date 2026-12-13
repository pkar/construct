# Development

```sh
make check   # gofmt, go vet, go test -race
make dist    # cross-build release binaries into dist/
```

Tests run against an in-process registry and need no network. CI
(`.github/workflows/ci.yml`) runs the same checks on Linux and macOS for
pushes to `main` and for pull requests.

## Releasing

Push a `v*` tag from a clean, tested `main`:

```sh
git tag -a vX.Y.Z -m vX.Y.Z
git push origin vX.Y.Z
```

`.github/workflows/release.yml` reruns the tests, runs `make dist` with the
tag (minus the `v`) as the version, and creates the GitHub release with the
binaries, `checksums.txt`, `LICENSE` and `NOTICE`. It fails rather than
overwrite a release that already exists for the tag.

`NOTICE` names the modules the binaries are built from. Change it with
`go.mod`.
