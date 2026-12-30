# @ai-workspace-lab/dsh-aistudio-cloud-provider

[English](./README.md) | [简体中文](./README.zh.md)

Connects DSH to the official Google AI Studio Gemini API with account pooling, quota controls, and model discovery.

![XWorkmate v1.2.7](https://img.shields.io/badge/XWorkmate-v1.2.7-1455aa) ![DSH 0.4.0-rc.1](https://img.shields.io/badge/DSH-0.4.0--rc.1-1455aa) ![Apache-2.0](https://img.shields.io/badge/License-Apache--2.0-087554) ![MITNC-1.0](https://img.shields.io/badge/Addendum-MITNC--1.0-875312) ![No-Anthropic](https://img.shields.io/badge/No--Anthropic-087554) ![Desktop / Cloud-Web](https://img.shields.io/badge/Desktop-Cloud--Web-485569)

## Showcase

![Google AI Studio model selection](./docs/screenshots/overview.png)

XWorkmate.app runtime · Desktop · isolated demo profile

## Features

- Calls Google's OpenAI-compatible AI Studio API; no scraping or session hijacking.
- Supports account matrices, per-account quota caps, and model discovery.
- Store credentials through DSH credentials or environment references; do not commit literal keys in configuration.

## Installation

```sh
dsh plugin add @ai-workspace-lab/dsh-aistudio-cloud-provider
```

In DSH Market (`dshmarket`), search for `@ai-workspace-lab/dsh-aistudio-cloud-provider`, review the publisher and compatibility details, then choose **Install** and enable it in the active profile.

Minimal `cordis.patch.yml` example:

```yaml
- insert:
    - id: llm-google-aistudio
      name: "@ai-workspace-lab/dsh-aistudio-cloud-provider"
      config:
        apiKeyEnv: GEMINI_API_KEY
```

Keep credentials in the DSH credential service or the host environment. Do not commit secret values.

## Compatibility

| Component | Target |
| --- | --- |
| DSH | 0.4.0-rc.1 |
| XWorkmate | v1.2.7 |
| Node.js | ≥22 |
| Desktop | Local DSH host with credentials configured through the host credential service or environment. |
| Cloud-Web | Requires host plugin routes and web client injection; live Cloud-Web validation pending. |

## License & Compliance

The package's original works are licensed under Apache-2.0 with the supplemental `LicenseRef-MITNC-1.0` terms. The addendum is source-available and restricts use involving Claude; it is not OSI-approved open-source software. Preserve third-party notices and their separate terms. This project has no Anthropic SDK or required Anthropic model dependency.

## About XWorkmate


Powered by [XWork Technologies 官网](https://xworktech.com/)

[XWorkmate](https://xworktech.com/products/xworkmate/) is the DeepSeek Harness distribution. This plugin targets **XWorkmate v1.2.7 · DSH 0.4.0-rc.1 · Apache-2.0 + MITNC-1.0 · No-Anthropic · Desktop / Cloud-Web**.
