<p align="center">
  <img src="docs/images/ganglion-banner.svg" alt="Ganglion: The Power to Train &amp; Fine Tune Your Own LLM" width="100%">
</p>

# Ganglion

Ganglion isn’t an inference engine. It’s the harness that coordinates the engines you choose, gives you one place to manage models and monitor inference, and adds controls that an engine may not provide on its own.

Ganglion also lets you train LoRA adapters to fine-tune open-weight models on your own infrastructure. Run the workflow locally so your training data stays on premises.

## Current State of the Project

If you’re reading this, you’ve been invited to help shape Ganglion. Your work with LoRA adapters or your experience building in AI can help us decide what to build next. Thank you for taking a look.

Ganglion is in a private preview. We’re looking for feedback on setup and everyday use, and we plan to publish the source after licensing and cross-platform verification are complete. No install is needed to give us a first impression: what’s clear, what’s missing, and what would you try first?

## Release status

This repository is being prepared for launch. The downloads below are earlier platform test builds, not builds of the current source candidate. Public downloads are not available yet. Private links require access to the release repository.

| Platform | Test build | Download or source |
| --- | --- | --- |
| Windows x64 | 0.1.13 MSI, tested privately | [Installer and SHA-256 (private draft)](https://github.com/peterjohannmedina/Ganglion-Internal/releases/tag/untagged-9080254309e5092564d4) |
| Ubuntu x64 | 0.1.13; live inference and Monitor metrics verified privately | [Ubuntu 0.1.13 source and install scripts (private)](https://github.com/peterjohannmedina/Ganglion-Internal/tree/release/ubuntu-0.1.13). No prebuilt installer on GitHub. |
| macOS Apple Silicon | 0.1.13 build 26; private preview, not notarized | [App ZIP and SHA-256 (private pre-release)](https://github.com/peterjohannmedina/Ganglion-Internal/releases/tag/v0.1.13-macos-build26) |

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

Project licensing is pending confirmation. Existing third-party notices and attributions are preserved; this private snapshot is not a public release.
