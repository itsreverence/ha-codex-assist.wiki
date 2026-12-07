# Compatibility and Limitations

Codex Assist is experimental pre-1.0 software.

## Current support target

- Home Assistant `2026.6.0` or newer.
- Installation from the default catalog: the built-in Marketplace on Home Assistant `2026.11` and newer, HACS on older versions.
- ChatGPT or Codex account sign-in through device-code auth.
- Native Home Assistant Assist conversation-agent registration.
- Native Home Assistant AI Task registration.
- Home Assistant Assist LLM API tool calls for exposed-entity control.
- Optional hosted web search.
- Structured AI Task output, supported image attachments, and image generation.
- Entry-level diagnostic usage, bonus-reset, and local token sensors (since `0.8.0`).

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

- Model and feature availability can change upstream and can vary by account.
- Account quota, bonus-reset, and extra-credit sensors rely on Codex's undocumented `GET /backend-api/wham/usage` endpoint, `x-codex-*` headers, and stream events, which can change upstream or leave unused windows as `unknown` on single-window plans.
- You may need to sign in again if OpenAI invalidates a token.
- Hosted web search uses Codex's undocumented standalone search endpoint. A built-in search tool still worked in one live check, which is not evidence that OpenAI retired it.
- Search answers have no source list you can rely on. Search results stay in memory so follow-up questions work.
- In the tested Home Assistant versions, clarification follow-up requires that the reply ends in `?`, `;`, or `？`, and still depends on model and satellite behavior. See [Features and Options](Features-and-Options#behavior-notes).
- Short, fixed error replies cover caught Assist conversation failures. AI Task errors and logs can contain additional details. They do not filter model-generated text, Home Assistant tool results, errors raised by Home Assistant itself, logs, or traces.
- A normal Assist chat may not show an attachment button. Test attachments on an AI Task action or surface that accepts them.
- Image attachments are limited to four files, 10 MiB per file, and 20 MiB in total.
- Real device control depends on Home Assistant entity exposure, aliases, and device reliability.

## Home Assistant 2026.10

Use Codex Assist `0.4.7` or newer with Home Assistant 2026.10. Earlier versions fail to load the conversation agent and AI Task entity because Home Assistant removed its old schema-converter helpers. Home Assistant 2026.6.0 remains the minimum supported version.

Codex Assist `0.4.8` also uses Home Assistant's current `ToolResult.data` API instead of the deprecated chat-log property. Older supported versions keep their compatibility path. If you are upgrading and setup fails, see [Troubleshooting](Troubleshooting#older-upgrade-problems).

## Home Assistant 2026.9

Use Codex Assist `0.4.4` or newer with Home Assistant 2026.9. That release matches schema conversion to the running Home Assistant version for both Assist tools and structured AI Tasks. Automated checks cover 2026.6.0, 2026.8.3, 2026.9.0, and 2026.10.0, including older versions with both schema libraries installed.

## Release maturity

Start with harmless devices and read-only questions. Confirm that ordinary Assist behavior works before you enable hosted search or use Codex Assist in household automations.
