# Features and Options

Codex Assist has two Home Assistant surfaces: an Assist conversation agent and an AI Task provider. They share one authenticated runtime, but they return different Home Assistant result types.

## Assist conversations

Select Codex Assist as the conversation agent in an Assist pipeline. It can:

- answer normal text or voice prompts;
- stream text while the model is responding;
- read exposed entity state;
- request simple actions through Home Assistant's native Assist LLM API;
- use hosted web search when you turn it on.

Home Assistant's **Assist exposed entities** list controls device access. Codex Assist does not add a raw service-call bridge.

## Hosted web search

Hosted web search is off by default. Turn it on in the Codex Assist options when you want the model to answer current-information questions.

When search is used:

- the current model turn and its conversation context go to the Codex backend;
- validated HTTP or HTTPS citations appear in a separate source card;
- the integration instructs the model to keep raw URLs and generated source sections out of spoken output;
- unsafe or malformed citation URLs are discarded.

Search remains disabled for schema-constrained AI Tasks. That prevents citation text from breaking structured output.

## AI Task

Codex Assist registers a native Home Assistant AI Task provider. Depending on the calling automation or integration, it can return:

- plain generated text;
- structured data validated against a supplied schema;
- a generated image;
- answers based on supported image attachments.

Attachment support belongs to AI Task surfaces that advertise it. A normal Assist chat may not show an upload button.

Image attachments are limited to four files, 10 MiB per file, and 20 MiB total. Unsupported or unreadable files are not sent as normal image input.

## Integration options

Open **Settings → Devices & services → Codex Assist → Configure**.

### Chat model

Choose from models discovered for the signed-in account or use one of the fallback values. Advanced users can enter a custom model slug. See [Choosing a Model](Choosing-a-Model).

### System prompt

Sets the standing instruction for the conversation agent. Start with the default. Keep custom prompts short and avoid telling the model to bypass Home Assistant's normal safety controls.

### Reasoning effort

Controls how much reasoning the selected model should use when that model supports the setting. Higher effort can take longer or use more of the account's allowance.

### Reasoning summary

Controls whether the backend returns a reasoning summary when supported. This is not a full hidden chain of thought.

### Text verbosity

Guides how concise or detailed the answer should be. Voice users usually get better results from shorter responses.

### Hosted web search

Allows the backend to search the web for current information. It is off by default. Enabling it changes what data can leave Home Assistant for a request, so review the [security policy](https://github.com/itsreverence/ha-codex-assist/blob/main/SECURITY.md).

### Image quality and image size

Set the defaults used for AI Task image generation. The available values are curated to match the integration's supported backend request shapes.

## Shared authentication

Conversation and AI Task requests share the same config entry and token coordinator. If the upstream account invalidates authentication, Home Assistant should offer reauthentication instead of asking you to paste a token.
