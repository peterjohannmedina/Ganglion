# Ganglion binary preview

[Open the GitHub release download page](https://github.com/peterjohannmedina/Ganglion/releases/tag/v0.1.13-binary-preview).

This private preview contains earlier platform test builds, not the full project source.

| Platform | Download | Notes |
| --- | --- | --- |
| Windows x64 | [0.1.13 MSI](https://github.com/peterjohannmedina/Ganglion/releases/download/v0.1.13-binary-preview/Ganglion-0.1.13-win-x64.msi) | Previously tested. Publisher signing has not been verified for this preview. |
| macOS Apple Silicon | [0.1.13 build 28 Monitor ZIP](https://github.com/peterjohannmedina/Ganglion/releases/download/v0.1.13-binary-preview/Ganglion-Monitor-0.1.13-build28-arm64.zip) | Not notarized. Some Ops features need a separately running compatible gateway. |
| Ubuntu x64 | [0.1.13 tarball](https://github.com/peterjohannmedina/Ganglion/releases/download/v0.1.13-binary-preview/Ganglion-0.1.13-ubuntu-x64-trainer.tar.gz) | Monitor and gateway. Extract, then run `./install.sh` without sudo. Includes the LoRA Trainer (Python 3.10+). |

Check the download against [SHA256SUMS](https://github.com/peterjohannmedina/Ganglion/releases/download/v0.1.13-binary-preview/SHA256SUMS-build28) before installing.

Upgrading from Mac build 26? Quit the old Monitor and move `Ganglion Monitor Avalonia.app` out of Applications before copying in `Ganglion Monitor.app`. Keep the old app for rollback and pin the new app to the Dock if needed.
