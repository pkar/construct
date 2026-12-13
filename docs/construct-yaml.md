# Build files

Anything past a one-liner belongs in a `construct.yaml`. One file can hold
several images that share defaults. [`examples/construct.yaml`](../examples/construct.yaml)
uses every feature:

```yaml
base: gcr.io/distroless/static-debian12:nonroot
platforms: [linux/amd64, linux/arm64]
images:
  - name: api
    tags:
      - registry.example.com/team/api:{git.short}
      - registry.example.com/team/api:latest
    push: true
    entrypoint: [/usr/local/bin/api]
    layers:
      - name: app
        contents:
          - dist/api-linux-{arch}:/usr/local/bin/api
    tests:
      - {file: /usr/local/bin/api, mode: "0755"}
  - name: worker
    oci-layout: out/worker
    layers:
      - contents: ["dist/worker-linux-{arch}:/worker"]
```

```sh
construct build -f construct.yaml            # every image
construct build -f construct.yaml api        # just api
construct build -f construct.yaml -tag registry.example.com/team/api:rc1 api
```

Rules:

- Top-level fields are defaults for each entry in `images:`. A file with no
  `images:` describes one image.
- Settings (`base`, `user`, `tags`, outputs, ...) replace the defaults.
  `layers`, `env`, `expose`, `volumes`, `tests`, and `rootfs.users` add to
  them. `labels` and `annotations` merge key by key.
- Command-line flags apply on top, to every selected image, by the same
  rules. So `-add` adds a layer item, and `-tag` replaces the tags.
- Relative paths are relative to the build file, wherever you run from.
  Unknown fields are errors.
- A layer item is either the `-add` string `SRC:DST[:OPTIONS]` or a mapping
  with exactly one of `src` (plus `dst`), `mkdir`, `symlink` (plus
  `target`), or `file` (plus `content`). Each can also take `mode`,
  `dirmode`, and `owner`.
- `entrypoint` and `cmd` take a list or a space-separated string. `[]`
  clears the base image's value.
- YAML reads a bare `{` inside `[ ]` as the start of a mapping, so quote
  values with `{git.short}` and similar in flow lists:
  `tags: ["app:{git.short}"]`. Block lists (`- app:{git.short}`) need no
  quotes.
