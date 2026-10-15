# Features and Options

> Sources card removal is merged into `main` for the next release. Version 0.4.10 still includes the backend card metadata. The previously inspected stock Assist browser does not display it.

Codex Assist has two Home Assistant surfaces: an Assist conversation agent and an AI Task provider. They share one authenticated runtime, but they return different Home Assistant result types.

## Assist conversations

Select Codex Assist as the conversation agent in an Assist pipeline. It can:

- answer normal text or voice prompts;
- stream text while the model is responding;
- read exposed entity state;
- request simple actions through Home Assistant's native Assist LLM API;
- use hosted web search when you turn it on.

Home Assistant's **Assist exposed entities** list controls device access. Codex Assist does not add a raw service-call bridge.

Starting with 0.4.9, the backend must confirm response completion before Codex Assist reports success or dispatches proposed tool calls. Text can still stream before completion. An interrupted response cannot undo text already delivered or actions from earlier completed responses. Incomplete generated images are not saved as successful results.

Starting with 0.4.10, Codex Assist can recover missing answer text from completed assistant messages when the stream can be matched safely. Silent, ambiguous, or conflicting responses fail explicitly. Failed conversation results do not include a Sources card.

Codex Assist asks the model to clarify ambiguous actions or targets before execution, with one concise question as the final sentence. It discourages unnecessary closing questions after ordinary answers, completed actions, or cancellation. This conversation guidance preserves your saved prompt and does not change AI Task instructions.

Home Assistant decides whether a reply continues the conversation. In tested versions, the final stripped text must end in `?`, ASCII `;` (U+003B), or fullwidth `？`. Other punctuation, including Arabic `؟`, does not trigger this native check. Codex Assist does not rewrite replies or force English. The guidance does not guarantee model compliance or physical satellite listening.

Caught conversation failures use short, fixed speech. General failures say "Sorry, I couldn't complete that." Failures that start reauthentication say "Codex Assist needs attention in Home Assistant." Account or usage limits say "Codex Assist cannot process this request because of an account or usage limit." Authentication failures without reauthentication, attachment validation failures, and history-limit failures use the general response.

The model also receives guidance to omit unsolicited technical diagnostics. This guidance does not filter generated replies or Home Assistant tool results. AI Task error behavior is unchanged.

## Hosted web search

Hosted web search is off by default. Turn it on in the Codex Assist options when you want the model to answer current-information questions.

Starting with Codex Assist 0.4.8, the existing web-search option uses Codex's standalone search endpoint for Assist conversations and unstructured AI Tasks. There is no selector between search implementations. The endpoint is undocumented and can change upstream.

When search is used:

- the current model turn, conversation context, model-generated search queries, and Home Assistant country setting go to the Codex backend;
- retrieved results are available to the model across tool calls and follow-up questions;
- conversation responses have no separate Sources card; custom API consumers no longer receive Sources metadata in `response.card`, which the previously inspected stock Assist browser did not render;
- the integration asks the model to keep raw URLs, markdown links, and source sections out of speech and use human-readable source names only, without guaranteeing compliance.

Search remains disabled for schema-constrained AI Tasks to preserve structured output.

## AI Task

Codex Assist registers a native Home Assistant AI Task provider. Depending on the calling automation or integration, it can return:

- plain generated text;
- structured data validated against a supplied schema;
- a generated image;
- answers based on supported image attachments.

Attachment support belongs to AI Task surfaces that advertise it. A normal Assist chat may not show an upload button.

Image attachments are limited to four files, 10 MiB per file, and 20 MiB total. In 0.4.9, an unreadable or oversized selected image accompanying nonblank instructions fails the request before it reaches the model. Non-image attachments remain ignored. Images in discarded conversation history are not read.

## Integration options

Open **Settings → Devices & services → Codex Assist → Configure**. The form keeps everyday controls visible and collapses the less common groups.

![Codex Assist settings overview](https://raw.githubusercontent.com/itsreverence/ha-codex-assist/main/assets/codex-assist-settings-overview.png)

This example shows the options layout from v0.4.3. Current versions also label the source of the discovered model list and flag saved models that are no longer listed. Model names shown in this older image are not availability recommendations.

### Everyday settings

- **Chat model** chooses from the signed-in account’s discovered models. Cached results and unverified fallback suggestions are labeled. An absent saved model remains selected until you replace it. See [Choosing a Model](Choosing-a-Model).
- **Response length** guides how concise or detailed normal text and voice answers should be.
- **Hosted web search** allows current-information searches. It is off by default. Enabling it changes what data can leave Home Assistant for a request, so review the [security policy](https://github.com/itsreverence/ha-codex-assist/blob/main/SECURITY.md).

### Advanced chat settings

- **System prompt** sets standing instructions for the conversation agent. Its multiline editor supports longer Markdown prompts. Start with the default and add only the guidance you need.
- **Reasoning effort** controls how much reasoning a supported model should use. Higher effort can take longer or consume more of the account's allowance.

The backend reasoning-summary preference is not shown as a normal option because Codex Assist does not expose that summary as a useful Home Assistant result. Existing stored values remain compatible.

### Image-generation defaults

- **Image quality** controls the default quality for AI Task image generation.
- **Image size** chooses square, landscape, or portrait output.

The available values are curated to match the integration's supported backend request shapes.

## Shared authentication

Conversation and AI Task requests share the same config entry and token coordinator. If the upstream account invalidates authentication, Home Assistant should offer reauthentication instead of asking you to paste a token.
