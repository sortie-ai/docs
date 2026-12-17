---
title: "Copilot CLI in Sortie"
description: "Sortie runs GitHub Copilot CLI in ACP mode. Find the reference for launching it, and the guide for writing its workflow."
author: Sortie AI
date: 2026-04-26
weight: 110
url: /reference/adapter-copilot/
sidebar:
  exclude: true
excludeSearch: true
---
Sortie runs [GitHub Copilot CLI](https://docs.github.com/en/copilot/using-github-copilot/using-github-copilot-in-the-command-line) in ACP mode, over the `agent-client-protocol` agent kind, which launches `copilot --acp`. There is no separate Copilot CLI adapter.

- [Copilot CLI on the Agent Client Protocol](/reference/agent-client-protocol-copilot/) describes the launch command, the credential, spend and usage limits, and how Sortie's tools reach Copilot CLI.
- [How to run Copilot CLI in ACP mode](/guides/run-copilot-cli-in-acp-mode/) gives a complete workflow and converts one that names `kind: copilot-cli`.

A workflow that names `kind: copilot-cli` loads through a temporary automatic conversion and draws a warning. The guide covers what to change to end it.
