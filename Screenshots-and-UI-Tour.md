# Screenshots and UI Tour

Codex Assist uses Home Assistant's normal integration, Assist, and AI Task screens. Device safety stays in Home Assistant's Assist exposed-entity settings, not in a separate Codex Assist safety mode. Both screenshots below are examples. They were not recaptured for the current release.

## Integration page (0.6.0)

Since 0.6.0, each conversation agent and the AI Task entity have their own settings, opened from the gear icon next to each.

![Codex Assist integration page with two conversation agents and one AI Task entity](https://raw.githubusercontent.com/itsreverence/ha-codex-assist/main/assets/codex-assist-agents.png)

## Options dialog (older example from v0.4.3)

Releases before 0.6.0 had a single options dialog.

![Codex Assist options dialog from v0.4.3](https://raw.githubusercontent.com/itsreverence/ha-codex-assist/main/assets/codex-assist-settings-overview.png)

This screenshot is from v0.4.3, so it does not match the current dialog exactly. Current versions show a status line above the settings that says where the model list came from, and they flag a saved model that is no longer listed. The model name in the picture is not a recommendation, and `gpt-5.4` has since been retired for ChatGPT sign-in. See [Choosing a Model](Choosing-a-Model). The group layout still applies:

- **Everyday settings** stays open and has the chat model, response length, and hosted web search.
- **Advanced chat settings** starts collapsed and has the system prompt and reasoning effort.
- **Image-generation defaults** starts collapsed and has image quality and image size.

The reasoning-summary setting is no longer shown. Existing stored values still work.

## Assist conversation (example)

![Example Assist chat in which Codex Assist reports that yard lights are on and turns them off](https://raw.githubusercontent.com/itsreverence/ha-codex-assist/main/assets/codex-assist-light-control.png)

This example uses an Assist pipeline to answer a state question and then run a simple follow-up action. The entity name is only an example, so use your own. Device access comes from the entities you expose to Assist, not from an unrestricted service bridge. See [Safe Entity Exposure](Safe-Entity-Exposure).

## Hosted-search results

There is no verified screenshot of a search answer. Backend tests check response data, not how a client renders it or how speech sounds, so test custom and mobile clients yourself.

## Share your own screenshots safely

Before you share a screenshot, crop or redact private URLs, account details, tokens, device codes, dashboard names, and private entities.
