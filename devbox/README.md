# devbox

A persistent dev-container image used as a workspace base for agents/CI: Node 22 (package manager: pnpm, via its standalone installer), common CLI tools (git, ripgrep, fd, python3, uv, jq, ssh), the base image's non-root `node` user (UID 1000) granted passwordless sudo, and AI coding agent CLIs preinstalled: [OpenCode](https://opencode.ai/) `opencode`, [Claude Code](https://claude.com/claude-code) `claude` and [antigravity](https://antigravity.google/) `agy`.

Timezone is fixed to `Asia/Singapore`.

## Usage

`opencode`, `claude` and `agy` (each via its official installer) always
install whatever they currently resolve as "latest" — there's no build arg to
pin any of them. After building, CI reads the installed OpenCode version from
the image (`opencode --version`) and uses it to tag the image as
`devbox:opencode<version>`, alongside a rolling `devbox:latest`.

```sh
docker build -t devbox -f devbox/Dockerfile devbox
docker run --rm -it devbox bash
```

Published for `linux/amd64` and `linux/arm64`.
