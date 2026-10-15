# Troubleshooting

> Sources card removal is merged into `main` for the next release. Version 0.4.10 still includes the backend card metadata. The previously inspected stock Assist browser does not display it.

## Setup fails after updating to Home Assistant 2026.10

Codex Assist versions before `0.4.7` fail to load the conversation agent and
AI Task entity on Home Assistant 2026.10. Logs may mention that
`homeassistant.helpers.llm` has no attribute `to_openapi` or `convert`.

Update to Codex Assist `0.4.7` or newer through HACS and restart Home Assistant.
You can keep your existing sign-in and settings. See
[issue #46](https://github.com/itsreverence/ha-codex-assist/issues/46).

## Setup or tool handling fails after updating to Home Assistant 2026.9

Codex Assist 0.4.3 can fail with `No module named 'voluptuous_openapi'`, followed
by `Platform codex_assist.ai_task not found`. Installing the old library alone
can leave Assist failing with `'_Unsupported' object is not iterable`.

Update to Codex Assist `0.4.4` or newer through HACS and restart Home Assistant
Core. You can keep the existing integration, sign-in, and settings. If you
manually edited the manifest as a workaround, redownload the integration to
restore the release files before restarting.

Home Assistant 2026.9 changed its schema converter. The fix uses the converter
paired with Home Assistant's serializer for both Assist tools and structured
AI Tasks. It does not require downgrading Home Assistant or manually installing
Python packages. See [issue #33](https://github.com/itsreverence/ha-codex-assist/issues/33).

## `conversation.codex_assist` does not appear

1. Restart Home Assistant after installing or updating.
2. Confirm **Codex Assist** appears under **Settings → Devices & services**.
3. Reload the config entry if the integration exists but the conversation entity is missing.
4. Check Home Assistant logs for `codex_assist` setup errors.

## Codex Assist appears but Assist does not use it

Confirm the selected Assist pipeline uses Codex Assist as its conversation agent. Installing the integration does not automatically change every pipeline.

## The agent answers but cannot control devices

This is usually an Assist exposure or naming issue. Check that:

- the target entity is exposed to Assist;
- the entity is available in Home Assistant;
- the device works when controlled manually;
- the request uses a clear name or alias.

Start with one exposed light before testing more complicated devices.

## Authentication stops working or model calls return 401

Codex Assist refreshes tokens before model calls. Upstream authentication can still be invalidated early, so the integration can refresh and retry once after an authentication rejection. It does not retry that invocation after delivering text or tool output. Invalid credentials lead to reauthentication.

Temporary authentication transport failures and malformed responses preserve saved credentials and cached model choices. Retry sign-in when connectivity recovers. A failed device-code exchange can require restarting sign-in with a new code. A temporary refresh failure can use the existing access token only while it remains valid and has not been rejected.

1. Open Home Assistant Repairs or the Codex Assist integration page.
2. Complete reauthentication if offered.
3. Retry a simple prompt.
4. Restart Home Assistant if the entity remains stuck after reauthentication.
5. Check logs for `codex_assist` errors.

Do not fix authentication by copying tokens or cookies from Codex CLI, an editor, or a browser session.

## A model is missing or stopped working

Open Codex Assist options to refresh the account’s model list and choose a replacement. If refresh fails, the form uses the last successful list from this session, or explicitly unverified fallback suggestions when no cache exists. A saved model missing from the list is labeled and kept until you replace it; the picker does not accept arbitrary new model IDs. See [Choosing a Model](Choosing-a-Model).

A model can appear in a list but still reject a feature for your account. Test a basic text prompt before testing hosted search or image generation.

## Hosted web search fails

1. Confirm **Enable hosted web search** is turned on in Codex Assist options.
2. Test an ordinary prompt with the same model. If that also fails, fix the model or authentication issue first.
3. Ask a clearly current question that requires search.
4. Check logs for a capability, authentication, quota, timeout, or transport error.
5. Try another discovered model if the current model does not support search for your account.

Codex Assist 0.4.8 changes the existing search option to use the standalone Codex search endpoint. Update through HACS and restart Home Assistant if an earlier version repeatedly fails after the built-in search tool runs. You can keep your sign-in and settings. The earlier failure does not affect every account or model.

Search uses an undocumented upstream endpoint and may vary by model or account. Do not repeatedly retry quota or authentication failures.

## Search answers have no source card

Codex Assist no longer attaches a separate Sources card. Custom API consumers no longer receive Sources metadata in `response.card`. The previously inspected stock Assist browser did not render it. Search evidence remains available to the model through tool handoffs and follow-up questions.

The integration asks the model to omit raw URLs, markdown links, and source blocks from speech and use human-readable source names only. This is prompt guidance, not an output filter. A generated `Sources` paragraph is not proof that claims were verified.

## AI Task is unavailable or fails

1. Confirm the Codex Assist AI Task entity is enabled and available.
2. Test a plain text-generation task before structured data or image generation.
3. If a structured task fails, simplify the schema and check logs for validation details.
4. If image generation fails, verify that the selected model and account support it, then review the configured image quality and size.
5. Reauthenticate if both Assist and AI Task fail with authentication errors.

## Image attachments are rejected

Attachments are supported on AI Task surfaces that advertise image input. A normal Assist chat may not show an upload button.

Use no more than four image files. Each file must be 10 MiB or smaller, and the combined size must not exceed 20 MiB. Confirm Home Assistant can read the files before retrying.

In 0.4.9, an unreadable or oversized selected image accompanying nonblank instructions fails explicitly instead of producing an answer that silently omits it. Non-image attachments remain ignored.

## A response ends before completion

Codex Assist reports a failure if the backend stream ends without confirming completion. Proposed tool calls from that incomplete response are not dispatched, and incomplete generated images are not saved as successful results. Text already delivered can be incomplete. Actions from earlier completed responses cannot be rolled back. Check the result before repeating a device request.

## A completed response has no answer

Update to Codex Assist 0.4.10 or newer and restart Home Assistant. The integration recovers text from completed assistant messages when it can do so safely. A response with neither nonblank answer text nor an allowed tool handoff fails explicitly. Ambiguous or conflicting text also fails. Failed conversation results omit the Sources card. Text already streamed cannot be retracted, so check device state before repeating an action.

## A clarification question does not reopen the microphone

Codex Assist 0.4.10 asks the model to put a needed clarification question last, with nothing after its question punctuation. Home Assistant's tested native check recognizes final `?`, ASCII `;` (U+003B), and fullwidth `？`. Other punctuation can leave continuation disabled. The integration preserves the model's language and does not override continuation flags, microphone settings, or timeouts.

The scripted HA pipeline and ESPHome adapter checks use synthetic backend responses. They do not prove that a physical satellite listens again after speech. [Issue #62](https://github.com/itsreverence/ha-codex-assist/issues/62) still needs reporter confirmation after release. Follow the repository's [live clarification checks](https://github.com/itsreverence/ha-codex-assist/blob/main/docs/TESTING.md#clarification-follow-ups) before claiming physical satellite support.

## Conversation errors are short but details still appear elsewhere

Codex Assist 0.4.10 maps caught integration failures to fixed conversation speech and limits its conversation failure logs to stage, exception class, recovery decisions, and integration filename and line. Raw exception messages and formatted tracebacks are omitted from those logs. Reauthentication guidance appears only when the integration starts reauthentication. Account-limit speech does not promise that waiting briefly will resolve the limit.

Model-generated replies, text already streamed, Home Assistant tool results, and framework-owned errors can still contain diagnostics. Explicitly requested troubleshooting remains allowed. This boundary does not redact every Home Assistant log or trace, and AI Task error behavior is unchanged. Review every diagnostic file before sharing it. See [issue #63](https://github.com/itsreverence/ha-codex-assist/issues/63) for the narrower integration error boundary.

## The response times out

Codex Assist allows a long streaming read interval, but the backend, network, proxy, or Home Assistant pipeline can still fail. In 0.4.10, caught conversation failures log the stage, exception class, recovery decisions, and integration filename and line without raw exception details. Review those diagnostics before sharing them.

Retry once only when the error looks transient. Reauthenticate for authentication failures and stop retrying quota or unsupported-feature errors.

## HACS installed an older version

HACS may cache available releases. Refresh HACS, confirm the release version, install the update, and restart Home Assistant.

## Share diagnostics safely

Starting with 0.4.9, diagnostic exports redact configured prompts in both entry data and options, alongside tokens. Stored settings are unchanged. This protection does not apply to backups or general Home Assistant logs. Review every file before sharing it.

## Where to report issues

Open a GitHub issue for normal bugs. Include the Home Assistant version, Codex Assist version, selected model, the failing feature, and redacted logs.

Do not post tokens, cookies, device codes, private URLs, config entries, or unredacted screenshots. For sensitive reports, follow the repository [Security Policy](https://github.com/itsreverence/ha-codex-assist/blob/main/SECURITY.md).
