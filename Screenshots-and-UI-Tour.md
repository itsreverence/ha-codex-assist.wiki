# Screenshots and UI Tour

Codex Assist keeps its Home Assistant UI intentionally small: pick a model, tune the system prompt if needed, and manage actual device safety through Home Assistant's Assist exposed-entity settings.

## Options

![Codex Assist options](https://raw.githubusercontent.com/itsreverence/ha-codex-assist/main/assets/codex-assist-options.png)

The options flow loads Codex model choices from the Codex backend when possible, falls back to known model slugs when discovery is unavailable, and still allows a custom model value for newly released or account-specific models.

The integration does not expose a separate safety-mode dropdown. Codex Assist always routes control through Home Assistant's normal Assist LLM tools, so the practical safety boundary is the set of entities you expose to Assist.

## Assist conversation

![Codex Assist light control chat](https://raw.githubusercontent.com/itsreverence/ha-codex-assist/main/assets/codex-assist-light-control.png)

This shows Codex Assist using Home Assistant's Assist pipeline to answer an exposed-entity state question, then perform a simple follow-up action. Device access still comes from Home Assistant's Assist exposed entities, not a raw unrestricted service bridge.

## Screenshots worth adding later

Good future candidates:

- Clean Assist exposed-entity screen showing the safety boundary.

Screenshots that probably do not earn space:

- generic integration card
- generic HACS install page
- noisy redacted entity lists
- failed conversation/error screenshots unless used in troubleshooting

## Screenshot rules

Before publishing screenshots:

- remove or crop private URLs
- hide tokens, codes, and account details
- avoid private device names where possible
- prefer dark-mode screenshots if they fit the docs style
- keep the README lean; put extra UI tour material here
