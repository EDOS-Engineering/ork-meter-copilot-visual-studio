# Ork Meter for GitHub Copilot in Visual Studio

Public runtime distribution for the Ork Meter plugin for GitHub Copilot in Visual Studio.
This repository holds no product source. It pins one reviewed runtime
release, by SHA-256, for each supported platform.

The first runtime pin is pending release review. Until `release.json` lands
here, this repository has nothing to install.

## What a pin is

A runtime release is one self-contained binary per platform
(Windows on amd64), built from private source.
The release operator delivers each version as immutable files under
`https://orkmeter.com/releases/copilot-visual-studio/<version>/`, with a
`manifest.json` that lists every binary's size and SHA-256.

`release.json` here records the one version this repository stands behind:
its version, source commit, and the file name, size and SHA-256 of each
platform's binary. The **Propose public runtime pin** workflow writes it. The
workflow reads the delivered release back from orkmeter.com, checks every
binary against the manifest, and opens a pull request. A person reviews and
merges that pull request; nothing is pinned automatically.

## Check a download yourself

After a pin lands, compare any runtime binary with `release.json`:

```powershell
Get-FileHash ork-meter-copilot-visual-studio-runtime-windows-amd64.exe -Algorithm SHA256
```

The digest must equal the `sha256` recorded for your platform.

## Licence

The runtime is EDOS proprietary software under [LICENSE](LICENSE) and the
[Ork Meter Terms of Service](https://orkmeter.com/terms). Third-party notices
are in [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt).

Report a security problem privately to security@edos.io.
