# vendored — packaging build inputs (not upstream code)

This orphan branch is maintained by the downstream packager
([gmipf/packaging-media-preservation](https://github.com/gmipf/packaging-media-preservation)).
It hosts the **vendored-crate source tarball** the RPM/deb recipes feed to the
build: the COPR chroot and the OBS build root have no network, so every crate
must travel inside the archive and `cargo` runs offline.

It is intentionally an orphan branch — unrelated to `main` and to any PR branch —
so it never interferes with upstream contribution. Each tarball is referenced by
the `Source0:` URL of the matching spec via
`https://raw.githubusercontent.com/gmipf/Redumper-GUI/vendored/<file>`.
