# frog-releases

Signed host binary releases for [Frog](https://usefrog.app).

`curl -fsSL https://usefrog.app/install | sh` and `frog upgrade` download
`frog-<os>-<arch>.tar.gz` + `checksums.txt` from the latest release here.
Artifacts carry keyless build-provenance attestations (`gh attestation verify`).