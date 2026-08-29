# Screenshots and UI Tour

Codex Assist uses Home Assistant's normal integration, Assist, and AI Task surfaces. Device safety stays in Home Assistant's Assist exposed-entity settings rather than a separate Codex Assist safety mode.

## Settings overview

![Codex Assist settings overview](https://raw.githubusercontent.com/itsreverence/ha-codex-assist/main/assets/codex-assist-settings-overview.png)

This documentation graphic mirrors the options hierarchy without presenting a staged Home Assistant screen as live evidence:

- **Everyday settings** stays open with chat model, response length, and hosted web search.
- **Advanced chat settings** starts collapsed with system prompt and reasoning effort.
- **Image-generation defaults** starts collapsed with image quality and image size.

Reasoning summary is no longer shown as a normal option because Codex Assist does not expose it as a useful Home Assistant result. Existing stored values remain compatible.

## Assist conversation

![Codex Assist light control chat](https://raw.githubusercontent.com/itsreverence/ha-codex-assist/main/assets/codex-assist-light-control.png)

This example uses an Assist pipeline to answer a state question and perform a simple follow-up action. Device access comes from Home Assistant's Assist exposed entities, not an unrestricted service bridge.

## Hosted-search results

When hosted web search is enabled and used, validated links appear in a separate source card. The integration instructs the model to omit raw URLs and generated source sections from spoken output. The project does not publish a staged search screenshot as proof of that behavior. Current search handling is covered by tests and release acceptance checks.

Before sharing your own screenshots, crop or redact private URLs, account details, tokens, device codes, dashboard names, and private entities.
