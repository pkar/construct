# Image config

| Flag | Meaning |
| --- | --- |
| `-base REF` | Base image, or `scratch` (default). |
| `-platform os/arch[/variant],...` | Target platforms. The default is `linux/<host arch>`. Several build an OCI image index, and the base must provide each one. |
| `-entrypoint`, `-cmd` | A JSON array or space-separated words. Unset inherits from the base, and `'[]'` clears it. A new entrypoint drops the inherited cmd, as in a Dockerfile. |
| `-env KEY=VALUE`, `-label KEY=VALUE` | Repeatable. Each replaces a base value with the same key. |
| `-workdir`, `-user`, `-stop-signal` | Override the base values. |
| `-expose PORT[/PROTO]`, `-volume PATH` | Repeatable. Added to the base's ports and volumes. |
| `-annotation KEY=VALUE` | Manifest annotation, also set on the index for multi-platform builds. Repeatable. |
| `-vcs=false` | Skip the Git annotations described below. |
| `-compression gzip\|zstd`, `-compression-level N` | Compression for new layers. zstd is smaller and faster to unpack, but the runtime pulling the image must support zstd layers (containerd has since 1.5), and the base must use OCI rather than Docker manifests. Levels run 1-9 for gzip and 1-22 for zstd. |

Inside a Git repository, `construct` sets `org.opencontainers.image.revision`
to the commit and `org.opencontainers.image.source` to the `origin` URL, with
any credentials stripped and SSH URLs rewritten as https. If the tree has
uncommitted changes, it prints a warning, because the revision then names a
commit that does not match the image contents.

Images built on a registry base also record
`org.opencontainers.image.base.name` and `.base.digest`, so scanners can tell
when the base has moved.

## Tags and stamping

`-tag` is repeatable. `-push` uploads to each repository once and adds the
remaining tags without uploading again. Tags, label values, and annotation
values can include:

| Variable | Value |
| --- | --- |
| `{git.commit}`, `{git.short}` | The HEAD commit, in full or abbreviated to at least 12 characters. |
| `{git.branch}` | The current branch. Fails on a detached HEAD. |
| `{git.tag}` | A tag pointing at HEAD. Fails if there is none. |
| `{env.NAME}` | An environment variable. Fails if it is unset. |

In tags, characters a tag cannot hold become `-`, so the branch
`feature/login` becomes `feature-login`.

```sh
construct build -add app:/app \
  -tag 'registry.example.com/app:{git.short}' \
  -tag 'registry.example.com/app:{git.branch}' \
  -label 'build.id={env.CI_PIPELINE_ID}' -push
```
