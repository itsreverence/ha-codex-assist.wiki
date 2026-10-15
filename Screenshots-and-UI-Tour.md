# Screenshots and UI Tour

> Sources card removal is merged into `main` for the next release. Version 0.4.10 still includes the backend card metadata. The previously inspected stock Assist browser does not display it.

Codex Assist uses Home Assistant's normal integration, Assist, and AI Task surfaces. Device safety stays in Home Assistant's Assist exposed-entity settings rather than a separate Codex Assist safety mode.

## Settings overview

![Codex Assist settings overview](https://raw.githubusercontent.com/itsreverence/ha-codex-assist/main/assets/codex-assist-settings-overview.png)

This native Home Assistant dialog shows the options hierarchy in Codex Assist v0.4.3:

- **Everyday settings** stays open with chat model, response length, and hosted web search.
- **Advanced chat settings** starts collapsed with system prompt and reasoning effort.
- **Image-generation defaults** starts collapsed with image quality and image size.

Reasoning summary is no longer shown as a normal option because Codex Assist does not expose it as a useful Home Assistant result. Existing stored values remain compatible.

## Assist conversation

![Codex Assist light control chat](https://raw.githubusercontent.com/itsreverence/ha-codex-assist/main/assets/codex-assist-light-control.png)

This example uses an Assist pipeline to answer a state question and perform a simple follow-up action. Device access comes from Home Assistant's Assist exposed entities, not an unrestricted service bridge.

## Hosted-search results

Codex Assist does not attach a separate Sources card. Custom API consumers no longer receive Sources metadata in `response.card`. The previously inspected stock Assist browser did not render it. The integration asks the model to omit raw URLs, markdown links, and source blocks from speech and use human-readable source names only, without guaranteeing compliance. Backend tests establish response data, not frontend rendering or audio behavior. There is no verified search screenshot here; custom and mobile clients need separate testing.

Before sharing your own screenshots, crop or redact private URLs, account details, tokens, device codes, dashboard names, and private entities.
