# Security

Report a hole privately: on GitHub, this repository's Security tab, then
"Report a vulnerability". Not in a public issue.

You get an answer within a week, and a fix or the reason there won't be
one before anything is made public. Only the latest release is fixed.

## What isn't a hole

- A build file is code. A run layer's script runs as root in a container
  your engine starts, and `-add` packs any host path you can read into
  the image: build only files you trust.
- construct pushes with your registry logins. It reads the Docker config
  and its credential helpers, and a build file's `tags` and `push` say
  where the image goes.
- `{env.NAME}` and `{git.*}` put values into tags, labels and
  annotations, and anyone who can pull the image can read those.
- `checksums.txt` is in the same release as the binaries. It catches a
  bad download, not a tampered release.
