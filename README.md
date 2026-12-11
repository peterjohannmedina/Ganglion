<p align="center">
  <img src="docs/images/ganglion-banner.svg" alt="Ganglion: The Power to Train &amp; Fine Tune Your Own LLM" width="100%">
</p>

# Ganglion

Ganglion isn’t an inference engine. It’s the harness that coordinates the engines you choose, gives you one place to manage models and monitor inference, and adds controls that an engine may not provide on its own.

Ganglion also lets you train LoRA adapters to fine-tune open-weight models on your own infrastructure. Run the workflow locally so your training data stays on premises.

## Current State of the Project

If you’re reading this, you’ve been invited to help shape Ganglion. Your work with LoRA adapters or your experience building in AI can help us decide what to build next. Thank you for taking a look.

Ganglion is in a public **binary preview**. The full project source is not included. We’re looking for feedback on setup and everyday use, and we plan to publish the source after licensing and cross-platform verification are complete. [Download the preview for your operating system](https://github.com/peterjohannmedina/Ganglion/releases/tag/v0.1.14-binary-preview), install Ganglion, and try it with your local model and inference engine. Then [open an issue](https://github.com/peterjohannmedina/Ganglion/issues/new) with your OS, Ganglion build, what you tried, and what worked or got in the way. If setup stops you before you can run inference, tell us where you got stuck.

## Release status

This public [binary preview](https://github.com/peterjohannmedina/Ganglion/tree/release/binary-preview) contains earlier platform test builds, not builds of the unified source candidate.

| Platform | Download |
| --- | --- |
| Windows x64 | [0.1.14 MSI](https://github.com/peterjohannmedina/Ganglion/releases/download/v0.1.14-binary-preview/Ganglion-0.1.14-win-x64.msi) |
| Ubuntu x64 | [0.1.14 tarball](https://github.com/peterjohannmedina/Ganglion/releases/download/v0.1.14-binary-preview/Ganglion-0.1.14-ubuntu-x64-trainer.tar.gz). Includes the LoRA Trainer. Extract and run `./install.sh`. |
| macOS Apple Silicon | [0.1.14 build 46 Monitor ZIP](https://github.com/peterjohannmedina/Ganglion/releases/download/v0.1.14-binary-preview/Ganglion-Monitor-0.1.14-build46-arm64.zip) (not notarized) |

[SHA-256 checksums](https://github.com/peterjohannmedina/Ganglion/releases/download/v0.1.14-binary-preview/SHA256SUMS) · [0.1.13 rollback downloads](https://github.com/peterjohannmedina/Ganglion/releases/tag/v0.1.13-binary-preview)

Upgrading from Mac build 26? Quit the old Monitor and move `Ganglion Monitor Avalonia.app` out of Applications before copying in `Ganglion Monitor.app`. Keep the old app for rollback and pin the new app to the Dock if needed.

## Features

- **LoRA fine-tuning.** Train and export adapters for compatible open-weight models using your own datasets and hardware.
- **Dynamic LoRA selection before inference.** Choose a compatible, registered adapter or run the base model without one. Adapter controls are available on supported routes.
- **Inference KV cache management.** See when cached prompt tokens are reused. On supported routes, manage file-backed cache snapshots so a compatible worker can reuse them after a restart.

## Inference Monitor

Watch inference as it happens. See when an engine is processing the prompt or generating tokens, and follow the activity across the CPU, memory, and GPU as the request moves through your system. Use the phase indicators and token rates to compare how different engines behave on your hardware. What the Monitor can show depends on the telemetry each engine provides.

| Without an active overlay | Live inference overlay |
| --- | --- |
| [![Ganglion Monitor idle](docs/images/inference-idle-preview.png)](docs/images/inference-idle.png) | [![Ganglion Monitor with the live decode overlay](docs/images/inference-active-preview.png)](docs/images/inference-active.png) |
| macOS, idle between requests. | Ubuntu, during live decode. |

## Localhost Compute Console

| Ganglion Ops | Ganglion LoRA Trainer |
| --- | --- |
| [![Ganglion Ops runtime control and inventory](docs/images/ganglion-ops-preview.png)](docs/images/ganglion-ops.png) | [![Ganglion LoRA Trainer dataset import and validation](docs/images/ganglion-lora-trainer-preview.png)](docs/images/ganglion-lora-trainer.png) |
| See which engines and models are ready, and load or unload supported models. Screenshot uses sample data in a local demo. | Import and validate a dataset, then train and export an adapter when the local model and tooling are configured. Screenshot shows import and validation mode. |

## Getting started

1. Choose your OS from [Release status](#release-status). Verify the downloaded package against its SHA-256 checksum before installing.
2. Install a compatible inference engine and download a model it supports before launching Ganglion.
3. Launch Ganglion Monitor and open **Ops**. Confirm it’s connected to your local gateway. The default address is `127.0.0.1:18471`.
4. Load a supported model and send a short request. Watch the **Inference** card for live metrics.

## Project and licenses

[Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0) is the chosen license for the planned release of Ganglion's first-party source code. This repository currently hosts a public binary preview, not the official source release. This notice does not change the terms of the existing preview installers or of any third-party components. Existing third-party notices and attributions still apply.
