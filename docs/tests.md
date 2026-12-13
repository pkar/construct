# Structure tests

Tests check a built image's files and config. They need no container
runtime. Put them under `tests:` in the build file:

```yaml
tests:
  - {file: /usr/local/bin/api, type: file, mode: "0755", owner: "0:0"}
  - {file: /etc/api/config.toml, contains: 'listen = ":\d+"'}
  - {file: /bin/api, target: /usr/local/bin/api}       # a symlink
  - {absent: /bin/sh}
  - name: runs as nonroot
    config:
      user: nonroot
      entrypoint: [/usr/local/bin/api]
      env: {TZ: UTC}           # env, labels, and expose must be present;
      labels: {team: core}     # other entries are allowed
      expose: [8080]
```

- `construct build` runs an image's tests before writing any output. If a
  test fails, nothing is pushed. Use `-test=false` to skip them.
- `construct test -f construct.yaml [IMAGE...]` builds in memory and runs
  the tests, writing nothing.
- `construct test -checks FILE SOURCE` runs the tests from FILE against an
  OCI layout directory or a registry image. FILE can be the build file
  itself (with `-image NAME` if it has several images) or a file holding
  only a `tests:` list.

Every platform of a multi-platform image is checked. Paths are checked as
stored and are not resolved through symlinks. `contains` is a Go regular
expression and reads at most 64 MiB of a file.
