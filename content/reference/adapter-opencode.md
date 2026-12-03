---
title: "OpenCode in Sortie"
description: "Sortie runs OpenCode in ACP mode. Find the reference for launching it, and the guide for writing its workflow."
author: Sortie AI
date: 2026-04-26
weight: 130
url: /reference/adapter-opencode/
sidebar:
  exclude: true
excludeSearch: true
---
Sortie runs [OpenCode](https://opencode.ai/docs/) in ACP mode, over the `agent-client-protocol` agent kind. There is no separate OpenCode adapter.

- [OpenCode on the Agent Client Protocol](/reference/agent-client-protocol-opencode/) describes the launch command, OpenCode's own configuration, the credentials, spend and usage limits, and how Sortie's tools reach OpenCode.
- [How to run OpenCode in ACP mode](/guides/run-opencode-in-acp-mode/) gives a complete workflow and converts one that names `kind: opencode`.

A workflow that names `kind: opencode` loads through a temporary automatic conversion. [Converted agent kinds](/reference/workflow-config/#converted-agent-kinds) describes it, and the guide covers what to change to end it.
