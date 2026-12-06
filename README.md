# frog-releases

Signed releases of the `frog` CLI for [Frog](https://usefrog.app).

- `curl -fsSL https://usefrog.app/install | sh` installs from the latest release; `frog upgrade` updates from it.
- Each release holds one archive per platform (`frog-<os>-<arch>.tar.gz`), `manifest.json` with the SHA-256 of every archive and of every executable inside it, and `manifest.json.sig`, a P-256 signature that the installer and `frog upgrade` check against Frog's release key before reading the manifest.
- The same signed files are also served from a mirror; the installer and `frog upgrade` use the first source whose signature verifies.
- Only the newest release is kept.
