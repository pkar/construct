# Layers and files

Each `-layer NAME` starts a new layer, and the `-add`, `-mkdir`, and
`-symlink` flags after it go into that layer. Put things that change rarely
(dependencies, assets) in early layers and your binary last, so pushes
upload only what changed.

```sh
construct build \
  -layer deps   -add vendor/lib:/opt/app/lib \
  -layer app    -add 'dist/app:/opt/app/bin/app:mode=0755,owner=65532' \
                -mkdir /var/lib/app:mode=0700,owner=65532:65532 \
                -symlink /usr/local/bin/app:/opt/app/bin/app \
  -tag registry.example.com/team/app:v1 -push
```

- `-add SRC:DST[:OPTIONS]` copies a host file or directory. A file whose
  `DST` ends in `/` keeps its name. `{os}`, `{arch}`, and `{variant}` in `SRC`
  expand per platform.
- Options: `mode=OCTAL` (files), `dirmode=OCTAL` (directories under a copied
  tree), `owner=UID[:GID]`. Without them, host permission bits are kept
  (including setuid, setgid, and sticky) and everything is owned by 0:0.
- A later item for the same path replaces an earlier one.

## A root filesystem without a distro

`scratch` has nothing in it, which breaks programs that look up users, TLS
roots, or time zones. Instead of switching to a distroless base, generate
those files:

| Flag | Adds |
| --- | --- |
| `-skeleton` | `/etc`, `/home`, `/root` (0700), `/tmp` and `/var/tmp` (1777), `/etc/nsswitch.conf`, and `/etc/passwd` and `/etc/group` with `root`, `nobody`, and `nonroot` (65532). |
| `-add-user NAME:UID[:GID[:HOME]]` | A user and group, with a home directory it owns (default `/home/NAME`). Repeatable. |
| `-ca-certs FILE` | A PEM bundle at `/etc/ssl/certs/ca-certificates.crt`. `system` uses the build machine's bundle. |
| `-tzdata DIR` | A zoneinfo tree at `/usr/share/zoneinfo`. `system` uses the build machine's. |

These go into one `rootfs` layer below your own layers. `-skeleton` and
`-add-user` need a `scratch` base, because the generated `/etc/passwd` would
replace the base image's. With `system`, the bundle and zone data come from
whichever machine runs the build, so pin them with a path if two machines
must produce the same digest.

A layer can also come from a script run in the base image: see
[run-layers.md](run-layers.md).

## Notes

- Layer contents are streamed from disk whenever a layer is hashed or
  uploaded, so large trees are not held in memory. Sources must not change
  while `construct` runs.
- Hard links in `-add` sources are stored as separate files, and devices,
  sockets, and FIFOs are rejected. Run layers keep hard links, devices,
  and FIFOs as the engine exports them.
