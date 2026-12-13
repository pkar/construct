# Outputs

At least one output is required. Several can be combined.

| Flag | Writes |
| --- | --- |
| `-push` | The image to every `-tag`. |
| `-oci-layout DIR` | An OCI layout. This replaces the layout's index, and the first tag is recorded as the image name. |
| `-tarball FILE` | A `docker load`/`podman load` tarball holding every tag. Single platform only. |
| `-load [-engine docker\|podman]` | Streams the image into `docker load` or `podman load`, with no file in between. For a multi-platform build, it loads the `linux/<host arch>` image. |

Build now, push or load later:

```sh
construct build -f construct.yaml -oci-layout ./out api
construct push ./out registry.example.com/team/api:v1
construct load ./out                     # tagged with the layout's image name
construct load -platform linux/arm64 -tag api:arm ./out
```

## Base images and pushing

A build on a registry base reads only the base's manifest and config. When
you push to the same registry, the base layers are mounted into the target
repository, so they are never downloaded. Pushing to a different registry
copies them across.

## Registry credentials

`construct` reads the Docker config (`~/.docker/config.json`, or
`$DOCKER_CONFIG`), including credential helpers, so log in with
`docker login`, `podman login --authfile ~/.docker/config.json`, or
`crane auth login`.

## Signing and SBOMs

Image signing and SBOMs are not built in. Use `cosign` or `syft` on the
pushed digest.
