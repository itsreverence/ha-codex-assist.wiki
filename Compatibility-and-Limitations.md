# Compatibility and Limitations

> Sources card removal is merged into `main` for the next release. Version 0.4.10 still includes the backend card metadata. The previously inspected stock Assist browser does not display it.

Codex Assist is experimental pre-1.0 software.

## Current support target

- Home Assistant `2026.6.0` or newer.
- Installation from the default HACS integration catalog.
- ChatGPT or Codex account sign-in through device-code auth.
- Native Home Assistant Assist conversation-agent registration.
- Native Home Assistant AI Task registration.
- Home Assistant Assist LLM API tool calls for exposed-entity control.
- Optional web search without a separate Sources card.
- Structured AI Task output, supported image attachments, and image generation.

## Home Assistant 2026.10

Use Codex Assist `0.4.7` or newer with Home Assistant 2026.10. Earlier versions
fail to load the conversation agent and AI Task entity because Home Assistant
removed its old schema-converter helpers. Home Assistant 2026.6.0 remains the
minimum supported version.

Codex Assist `0.4.8` also uses Home Assistant's current `ToolResult.data` API instead of relying on the deprecated chat-log property. Older supported versions keep their compatibility path.

## Home Assistant 2026.9

Use Codex Assist `0.4.4` or newer with Home Assistant 2026.9. This release
matches schema conversion to the running Home Assistant version for both Assist
tools and structured AI Tasks. Home Assistant 2026.6.0 remains the minimum.
Automated compatibility checks cover 2026.6.0, 2026.8.3, 2026.9.0, and 2026.10.0,
including older versions with both schema libraries installed.

## Important caveat

This project is not affiliated with OpenAI or Home Assistant.

It follows the authentication approach used by the official OpenAI Codex CLI, but the downstream Codex service interface is not presented as a stable public third-party API for Home Assistant integrations. Model availability, request fields, and streamed event shapes may change with upstream Codex updates.

## What Codex Assist is not

Codex Assist is not:

- the official Home Assistant OpenAI Conversation integration;
- an OpenAI API-key integration;
- a raw Home Assistant service-call bridge;
- a bypass around Assist exposed-entity controls;
- a separate attachment-upload server;
- a guarantee that every ChatGPT plan or model supports every backend feature.

## Known limitations

- In 0.4.10, clarification guidance supports Home Assistant's native continuation check. Tested versions recognize final `?`, ASCII `;` (U+003B), and fullwidth `？`. Model compliance and physical ESPHome microphone reopening are not guaranteed. Other question punctuation, including Arabic `؟`, does not trigger that native check.
- Short, fixed conversation errors cover caught integration failures. They do not filter all model-generated text, Home Assistant tool results, framework-owned errors, logs, or traces. AI Task error behavior is unchanged.
- Model and feature availability can change upstream or vary by account.
- Reauthentication may be needed if Codex invalidates a token.
- Since 0.4.8, web search uses Codex's undocumented standalone endpoint. Built-in search still worked in one live control; this is not evidence that OpenAI retired it.
- Conversation responses have no separate Sources card. Custom API consumers no longer receive Sources metadata in `response.card`. The previously inspected stock Assist browser did not render it. Search evidence and raw provider annotations remain in private native replay state.
- A normal Assist chat may not expose an attachment button. Attachment testing should use an AI Task surface that advertises attachment support.
- Image attachments are limited to four files, 10 MiB per file, and 20 MiB total.
- Real device control depends on Home Assistant entity exposure, aliases, and device reliability.

## Release maturity

Start with harmless devices and read-only questions. Prove ordinary Assist behavior before enabling hosted search or using Codex Assist in household automations.
