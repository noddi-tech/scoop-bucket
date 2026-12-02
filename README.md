# Noddi and Dekkfix command line for Windows

Public Scoop bucket for the `noddi` and `dekkfix` commands: sign in and
manage your car-service bookings from a terminal. No GitHub account needed.

```powershell
scoop bucket add noddi https://github.com/noddi-tech/scoop-cli
scoop install noddi/noddi
scoop install noddi/dekkfix
```

Then sign in. The first command opens the browser; the second prints a code
to approve on another device.

```powershell
noddi auth login
noddi auth login --device
```

Upgrade with `scoop update noddi`. macOS and Linux:
[noddi-tech/homebrew-cli](https://github.com/noddi-tech/homebrew-cli).

## How releases get here

The binaries are attached to `navio-cli-<version>` releases in
[noddi-tech/homebrew-cli](https://github.com/noddi-tech/homebrew-cli/releases).
The release workflow sends `update-manifest`, and
[`update-manifest.yml`](.github/workflows/update-manifest.yml) sets the
manifest's version, url and hash from that release.
