# MAKO.A1 downloads

The public half of MAKO.A1's release pipeline. The
source lives in a private repo; this repo holds only
what the public needs:

- **Releases** — the Windows installer
  (`MAKO.A1-Setup-<version>.exe`), the macOS beta zip
  and the Linux tarball, one release per version.
- **version.json** — the update manifest the plugin
  checks (served via GitHub Pages). It names the latest
  version and points at the latest release. The release
  workflow updates it on every publish; do not edit it
  by hand.

Setup (one time): enable GitHub Pages for this repo —
Settings → Pages → deploy from branch `main`, folder
`/ (root)`, Enforce HTTPS on. The manifest then serves
at https://jromejko.github.io/mako-a1-downloads/version.json,
which is the address compiled into the plugin.
