# Screenshots and UI Tour

Codex Assist uses Home Assistant's normal integration, Assist, and AI Task surfaces. Device safety stays in Home Assistant's Assist exposed-entity settings rather than a separate Codex Assist safety mode.

## Options

![Codex Assist options](https://raw.githubusercontent.com/itsreverence/ha-codex-assist/main/assets/codex-assist-options.png)

The options flow includes:

- chat model and system prompt;
- reasoning effort and reasoning summary;
- text verbosity;
- optional hosted web search;
- image quality and image size for AI Task image generation.

The screenshot is cropped to the integration dialog and contains no private Home Assistant host, dashboard, account, or entity details.

## Assist conversation

![Codex Assist light control chat](https://raw.githubusercontent.com/itsreverence/ha-codex-assist/main/assets/codex-assist-light-control.png)

This example uses an Assist pipeline to answer a state question and perform a simple follow-up action. Device access comes from Home Assistant's Assist exposed entities, not an unrestricted service bridge.

## Hosted-search results

When hosted web search is enabled and used, validated links appear in a separate source card. The integration instructs the model to omit raw URLs and generated source sections from spoken output. The project does not publish a staged search screenshot as proof of that behavior. Current search handling is covered by tests and release acceptance checks.

Before sharing your own screenshots, crop or redact private URLs, account details, tokens, device codes, dashboard names, and private entities.
