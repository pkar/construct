# Pinning base images

A tag like `distroless/static:nonroot` moves. To control when your images
pick up a new base, lock it:

```sh
construct lock -f construct.yaml        # writes construct.lock next to it
git add construct.lock
construct build -f construct.yaml       # builds on the locked digests
construct build -f construct.yaml -locked   # in CI: fail if a base is not locked
```

The lock also pins run layers; see
[Caching and the lock file](run-layers.md#caching-and-the-lock-file).

`construct.lock` maps each base reference to the digest its registry served
when you ran `lock`. Run `lock` again to move to newer bases. When the build
file sits next to a `construct.lock`, builds use it automatically.
Otherwise, pass `-lock FILE`. Without `-locked`, a build adds any base the
lock is missing.

Without a build file:
`construct lock -lock bases.lock -base REF [-base REF...]`.
