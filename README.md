# Awesome Skydive

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
[![CC0](https://img.shields.io/badge/license-CC0--1.0-lightgrey.svg)](LICENSE)

> A curated list of open-source implementations, research projects, and independent alternatives for OpenAI Skydive-style real-time computer-use agents.

This list covers projects that combine live screen understanding, voice or text interaction, planning, computer control, safety gates, and tool integrations such as MCP.

## Contents

- [Scope](#scope)
- [Direct OpenAI Skydive clients](#direct-openai-skydive-clients)
- [Independent Skydive-style agents](#independent-skydive-style-agents)
- [Android and mobile](#android-and-mobile)
- [Protocol research](#protocol-research)
- [Evaluation and benchmarks](#evaluation-and-benchmarks)
- [Selection criteria](#selection-criteria)
- [Contributing](#contributing)
- [Disclaimer](#disclaimer)

## Scope

Projects are grouped by how they connect to Skydive-like capabilities.

- **Direct clients** connect to OpenAI's private Skydive service or explicitly target its reverse-engineered WebRTC protocol.
- **Independent agents** implement a similar interaction model with their own provider and execution layers.
- **Research projects** document protocols, build probes, or provide evaluation environments.

Projects are included for a concrete reason, such as a working client, a useful architecture, a meaningful safety mechanism, or a reproducible research contribution.

## Direct OpenAI Skydive clients

Projects in this section require ChatGPT or Skydive access and may depend on undocumented service behavior.

- [qybaihe/skyphone](https://github.com/qybaihe/skyphone) — Rust CLI and Android app that streams a phone screen to Skydive over WebRTC, with voice and text commands, multi-device support, MCP, and annotations. It currently documents limitations around confirmation dialogs, app allowlists, and rate limits.
- [colonelpanic8/freefall](https://github.com/colonelpanic8/freefall) — Native Rust desktop and Kotlin Android client for Linux, Windows, and Android with H.264 video, Opus audio, overlays, wake-word support, and local action controls. It explicitly targets the undocumented Skydive protocol.
- [fundotinc/joyride](https://github.com/fundotinc/joyride) — Experimental Android port using an Accessibility Service to share the screen and microphone with Skydive. Useful as a small Android reference implementation.
- [kevinjosethomas/skydive](https://github.com/kevinjosethomas/skydive) — Unofficial Python WebRTC client built with `aiortc`, with custom video, audio, and action-space components for games, robotics, and evaluations. The project documents that it is an independent reference implementation rather than a supported public API.

## Independent Skydive-style agents

These projects recreate the real-time screen, voice, planning, execution, and safety workflow with multiple model providers or local models.

- [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall) — Cross-platform voice and screen agent for macOS, Windows, and Linux with provider support for OpenAI, Anthropic, Gemini, OpenRouter, and local models. Includes a planner, fast decision loop, safety gate, MCP, and dry-run modes.
- [saadkamal/opensky](https://github.com/saadkamal/opensky) — Cross-platform desktop agent with ChatGPT, Gemini Live, OpenAI API, OpenRouter, DeepSeek, Ollama, and Qwen support. Provides local operation and approval prompts for sensitive actions.
- [lymvista/DeskDive](https://github.com/lymvista/DeskDive) — Native Rust desktop agent focused on low latency, local safety gates, MCP, screen overlays, and immediate pause when a user physically takes over the mouse or keyboard.
- [ThinkFlowLab/openSkydive](https://github.com/ThinkFlowLab/openSkydive) — Cross-platform implementation using accessibility trees and screenshots, with model-provider flexibility, MCP, dry-run mode, guide mode, and local-first controls.
- [Valen-Team/open-skydive](https://github.com/Valen-Team/open-skydive) — Cross-platform desktop agent with local speech and OCR, click approval, local vision, and MCP integrations.
- [Steelman-Labs/open-skydive](https://github.com/Steelman-Labs/open-skydive) — macOS-focused open-source analogue using local speech backends and an OpenAI-compatible planning API.
- [UllrAI/OpenSkydive](https://github.com/UllrAI/OpenSkydive) — SwiftUI and AppKit macOS preview with an offline browser demo, on-device speech, OpenRouter support, and interruptible actions.
- [Anil-matcha/open-skydive](https://github.com/Anil-matcha/open-skydive) — Voice and screen agent with macOS, Windows, and Linux clients, multiple hosted and local providers, dry-run and background modes, and MCP support.

## Android and mobile

- [LarryWg/freedive](https://github.com/LarryWg/freedive) — Android 12+ open-source agent with voice and text control, Accessibility-based execution, local and remote providers, and support for cancellation.
- [MuhammadAashirAslam/Skyfall](https://github.com/MuhammadAashirAslam/Skyfall) — Early Android prototype using Gemini Live and other providers, with a safety gate, BYOK configuration, and a hardware kill switch.
- [qybaihe/skyphone](https://github.com/qybaihe/skyphone) — Also listed above because it is both a direct Skydive client and one of the more complete Android implementations in this space.

## Protocol research

- [TKasperczyk/jarvis-arc](https://github.com/TKasperczyk/jarvis-arc) — Skydive protocol notes, a command wire specification, binary inspection scripts, a WebRTC probe, and a Hyprland proof of concept.
- [kevinjosethomas/skydive API notes](https://github.com/kevinjosethomas/skydive/blob/main/docs/API.md) — Practical documentation of the observed `/realtime/sd` handshake, media formats, data-channel events, command batches, and client-side result reporting.
- [krazyjakee/chutewire](https://github.com/krazyjakee/chutewire) — Independent screenshot, MCP, and offline WebRTC experiments designed to explore an interoperable interface while live Skydive access is unavailable.

## Evaluation and benchmarks

- [MiG-NJU/MiniSkydive](https://github.com/MiG-NJU/MiniSkydive) — Full-duplex desktop-agent research project with macOS, Windows, and Android support, multiple real-time model backends, and the Skydive-Arena and OSWorld-Verified evaluation materials.
- [OSWorld](https://github.com/xlang-ai/OSWorld) — General computer-use benchmark for evaluating agents on realistic desktop tasks.
- [sunggukcha/tickcua](https://github.com/sunggukcha/tickcua) — Browser demo and evaluation resources for a screen agent that tracks brief alerts and clicks the right report after a job list reorders. Limited to four commands on a fixed-column interface.
- [WorkArena](https://github.com/ServiceNow/WorkArena) — Browser and enterprise-workflow benchmark that can complement desktop-agent evaluations.

## Selection criteria

An entry should satisfy at least one of the following conditions.

- It has a working implementation that readers can run or inspect.
- It provides a distinctive architecture or safety mechanism.
- It contributes useful protocol research, tooling, or reproducible evaluation material.

Entries should also have a clear license, a specific description, and a link to the canonical repository. Direct protocol clients must state their dependency on private or undocumented services. Projects with only a landing page, an unverified claim, or no meaningful source code are excluded.

## Contributing

Contributions are welcome. Please read [CONTRIBUTING.md](CONTRIBUTING.md) before opening a pull request.

## Disclaimer

OpenAI Skydive is a product and service operated by OpenAI. Projects in this list are independent open-source projects unless explicitly stated otherwise. Direct clients may rely on private endpoints, account entitlements, or behavior that can change without notice. Review a project's license, security model, data flow, and current maintenance status before using it.

## License

This list is released under [CC0 1.0](LICENSE).
