# construct

`construct` builds OCI container images from local files without Docker, a
daemon, or root. It takes a base image (or `scratch`), adds your files as
layers, sets the image config, and pushes the result to a registry, writes
an OCI layout or a `docker load` tarball, or loads it straight into Docker
or Podman.

Builds are reproducible. Tar entries are sorted, owned by root unless you
say otherwise, and stamped with `SOURCE_DATE_EPOCH` (the Unix epoch when
unset), so the same inputs give the same digest.

The one exception is run layers (`-run`), which install packages or run
any other script inside the base image. They need a container engine and
are cached and pinned instead; see [docs/run-layers.md](docs/run-layers.md).

## Install

```sh
curl -fsSL https://raw.githubusercontent.com/pkar/construct/main/install.sh | sh
```

To read the script first, download it and run it yourself:

```sh
curl -fsSLO https://raw.githubusercontent.com/pkar/construct/main/install.sh
less install.sh
sh install.sh
```

To install somewhere else, set `CONSTRUCT_INSTALL_DIR`:

```sh
curl -fsSL https://raw.githubusercontent.com/pkar/construct/main/install.sh | CONSTRUCT_INSTALL_DIR=/usr/local/bin sh
```

The installer resolves the latest release once and fetches everything from
that tag. It uses `curl`, or a logged-in `gh` CLI when there is one, which
avoids anonymous GitHub rate limits. On Linux amd64/arm64 and macOS arm64 it
downloads the binary and checks it against the release's `checksums.txt`; on
other Linux/macOS targets it builds that tag with Go. It installs to
`~/.local/bin` by default. Checksums catch corrupted downloads; they are not independent signatures.

From source:

```sh
make install            # builds bin/construct and installs to ~/.local/bin
make install BINDIR=/usr/local/bin
make install PREFIX=/opt/construct   # installs to /opt/construct/bin
```

Tagged releases publish `construct-linux-amd64`, `construct-linux-arm64`,
`construct-darwin-arm64`, and `checksums.txt` on the GitHub releases page,
if you would rather download by hand.

## Quick start

Push a static Go binary on an empty base:

```sh
GOOS=linux GOARCH=amd64 CGO_ENABLED=0 go build -o app ./cmd/app
construct build \
  -platform linux/amd64 \
  -add app:/usr/local/bin/app \
  -entrypoint /usr/local/bin/app \
  -tag registry.example.com/team/app:v1 \
  -push
```

`build` prints the image digest. With `-push` it prints one
`repo@sha256:...` reference per repository instead.

Anything past a one-liner belongs in a `construct.yaml`
([docs/construct-yaml.md](docs/construct-yaml.md)); `examples/` has two.

| Command | |
| --- | --- |
| `construct build [flags]` | builds an image from a base and local files |
| `construct push [flags] DIR REF` | pushes the image or index in an OCI layout to `REF` |
| `construct load [flags] DIR` | loads the image in an OCI layout into Docker or Podman |
| `construct lock [flags] [IMAGE...]` | pins base images to digests in `construct.lock` |
| `construct test [flags] [IMAGE...]` | checks the files and config of built images |

`construct COMMAND -h` lists a command's flags.

## Docs

| Doc | What's in it |
| --- | --- |
| [docs/construct-yaml.md](docs/construct-yaml.md) | build files, several images in one, how defaults and flags merge |
| [docs/layers.md](docs/layers.md) | `-layer`, `-add`, `-mkdir`, `-symlink`, a root filesystem on `scratch` |
| [docs/run-layers.md](docs/run-layers.md) | scripts run in the base image, the engines, the cache and the lock |
| [docs/image-config.md](docs/image-config.md) | the config flags, Git annotations, tags and `{git.*}`/`{env.*}` stamping |
| [docs/outputs.md](docs/outputs.md) | `-push`, OCI layouts, tarballs, `-load`, registry credentials |
| [docs/lock.md](docs/lock.md) | pinning base images in `construct.lock` |
| [docs/tests.md](docs/tests.md) | structure tests on a built image's files and config |
| [docs/development.md](docs/development.md) | `make check` and releasing |

## Security

Report a hole privately, as `SECURITY.md` says. A build file is code:
build only ones you trust.

## License

MIT (`LICENSE`), Copyright (c) 2026 pkar. `NOTICE` lists what's included
from others.
