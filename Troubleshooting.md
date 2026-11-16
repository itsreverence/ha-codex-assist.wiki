# Troubleshooting

Work down from the top. The common first-run problems come first and the older upgrade problems come last.

## Sign-in problems

These messages appear in the Home Assistant sign-in dialog. Sign-in has two **Submit** steps, one to request a code and one after you approve it in a browser. See [Installation](Installation#sign-in).

| Message | What to do |
| --- | --- |
| That code has not been approved yet. | Finish signing in on the browser page and enter the code. Wait a few seconds, then select **Submit** again. |
| That code expired after 15 minutes. Submit again to get a new code. | Select **Submit** for a new code, then enter it within 15 minutes. Since 0.7.0. |
| Codex sign-in failed. Restart setup and try again. | Sign-in could not finish with that code. Close the dialog and start again to get a new code. |
| Could not request a Codex device code. Check network access from Home Assistant and try again. | Home Assistant could not reach the sign-in service. Check its network access and try again later. If it keeps failing, confirm that device-code login is allowed for your account in OpenAI's [authentication guide](https://learn.chatgpt.com/docs/auth). |
| Your account returned no visible models. | Try again later, or restart setup with another account. |
| Choose a model from the displayed list. | Pick one of the models in the dropdown. The list does not accept typed names. |
| Codex Assist is already configured. | Codex Assist supports one entry. Select **Reconfigure** on the existing entry to sign in again or change accounts. |

If sign-in fails because of a connection problem or an invalid response, retry after the service recovers. If a code cannot be exchanged, restart sign-in to get a new one. Since 0.7.0, the Home Assistant log also records the cause of each failure, such as the HTTP status the sign-in service returned. Look for `Could not request a Codex device code` or `Codex device sign-in failed`.


## `conversation.codex_assist` does not appear

1. Restart Home Assistant after installing or updating.
2. Confirm that **Codex Assist** appears under **Settings → Devices & services**.
3. Reload the config entry if the integration exists but the conversation entity is missing.
4. Check the Home Assistant logs for `codex_assist` setup errors.

## An agent replies "Error preparing LLM API"

The agent has the admin-only **Home Assistant** tools selected and the request did not come from an admin user. Voice satellites and many automations make requests without one. Use that agent from an admin account, or give the satellite's pipeline an agent with only **Device control**. See [Home Assistant tools](Features-and-Options#home-assistant-tools).

## An agent does not use an MCP server's tools

Check that the MCP server's tool set is selected under the agent's **Advanced chat settings → Home Assistant tools**, and that the Model Context Protocol integration is loaded. A choice labeled "saved; not currently available" means its integration is not loaded. Codex Assist also leaves out tools whose names Codex cannot call. Enable debug logging for `custom_components.codex_assist` to see which tools were left out and why.

## Codex Assist appears but Assist does not use it

Confirm that the Assist pipeline you are testing uses Codex Assist as its conversation agent. Installing the integration does not change any pipeline. See [Installation](Installation#choose-codex-assist-in-your-pipeline).

## The agent answers but cannot control devices

This is usually an exposure or naming problem. Check that:

- the target entity is exposed to Assist, as described in [Safe Entity Exposure](Safe-Entity-Exposure);
- the entity is available in Home Assistant;
- the device works when you control it by hand;
- the request uses a clear name or alias.

Start with one exposed light before you test more complicated devices.

## Authentication stops working or model calls return 401

Codex Assist refreshes tokens before model calls. OpenAI can still invalidate authentication early, so the integration refreshes and retries once after an authentication rejection. It does not retry after it has delivered text or tool output. Rejected credentials lead to reauthentication.

Temporary connection failures and malformed responses keep your saved credentials and cached model choices. A temporary refresh failure does not ask you to sign in again. Assist and AI Task can keep using the current token while it is still valid. If it has expired, try your request again after the service recovers.

1. Open Home Assistant Repairs or the Codex Assist integration page.
2. Complete reauthentication if Home Assistant offers it. If it does not, select **Reconfigure** on the Codex Assist entry.
3. Retry a simple prompt.
4. Restart Home Assistant if the entity stays stuck after reauthentication.
5. Check the logs for `codex_assist` errors.

Do not fix authentication by copying tokens or cookies from Codex CLI, an editor, or a browser session.

## A model is missing or stopped working

Open the affected agent's settings (the gear icon next to it on the Codex Assist integration page) to refresh your account's model list, then choose a replacement. If the refresh fails, the form shows the last successful list from this session, or fallback suggestions marked as unverified when there is no cache. A saved model that is no longer listed is labeled and kept until you replace it. The picker does not accept typed model names. See [Choosing a Model](Choosing-a-Model).

A model can appear in the list and still reject a feature for your account. Test a basic text prompt before you test hosted search or image generation.

## Hosted web search fails

1. Confirm that **Enable hosted web search** is on in the settings of the agent or AI Task entity you are using.
2. Test an ordinary prompt with the same model. If that also fails, fix the model or authentication problem first.
3. Ask a question that clearly needs current information.
4. Check the logs for a capability, authentication, quota, timeout, or connection error.
5. Try another model from your list if the current one does not support search for your account.

Search uses an undocumented upstream endpoint and may vary by model or account. Do not keep retrying quota or authentication failures. If you see repeated failures after the built-in search tool runs, update through the Marketplace or HACS to 0.4.8 or newer and restart Home Assistant. You can keep your sign-in and settings.

## Search answers show no list of sources

Do not expect a separate source list in the reply. The integration asks the model to leave raw URLs, markdown links, and source blocks out of speech and to name sources in plain words. That is guidance, not an output filter, and a "Sources" paragraph in a reply does not show that the claims were checked. Search results stay available to the model for follow-up questions.

## AI Task is unavailable or fails

1. Confirm that the Codex Assist AI Task entity is enabled and available.
2. Test a plain text task before you try structured data or image generation. [Features and Options](Features-and-Options#run-a-data-task) has a working example.
3. If a structured task fails, simplify the schema and check the logs for validation details.
4. If image generation fails, confirm that the selected model and your account support it, then review the image quality and size options.
5. Reauthenticate if both Assist and AI Task fail with authentication errors.

## Image attachments are rejected

Attachments work on AI Task actions and surfaces that accept images. A normal Assist chat may not show an upload button.

Use at most four image files. Each file must be 10 MiB or smaller, and the total must not exceed 20 MiB. Confirm that Home Assistant can read the files before you retry.

Since 0.4.9, an unreadable or oversized image sent with nonblank instructions fails the request instead of producing an answer that silently leaves it out. Non-image attachments are ignored.

## A response ends before completion

Codex Assist reports a failure if the backend stream ends without confirming completion. Tool calls proposed in that response are not run, and incomplete generated images are not saved. Text you already saw or heard can be incomplete. Actions from earlier completed responses cannot be rolled back, so check the device before you repeat a request.

## A completed response has no answer

Update to Codex Assist 0.4.10 or newer and restart Home Assistant. The integration recovers text from completed assistant messages when it can do so safely. A response with neither nonblank answer text nor an allowed tool call fails explicitly, and so does ambiguous or conflicting text. Text already streamed cannot be taken back, so check device state before you repeat an action.

## A clarification question does not reopen the microphone

Codex Assist asks the model to put a needed clarifying question last. Home Assistant's native check in the tested versions recognizes a final `?`, ASCII `;` (U+003B), or fullwidth `？`. Other punctuation, such as Arabic `؟`, can leave continuation off. The integration keeps the model's language and does not change continuation flags, microphone settings, or timeouts.

The scripted pipeline and ESPHome adapter checks use synthetic backend responses, so they do not prove that a physical satellite listens again. [Issue #62](https://github.com/itsreverence/ha-codex-assist/issues/62) still needs confirmation from the reporter after release. For maintainers, the [live clarification checks](https://github.com/itsreverence/ha-codex-assist/blob/main/docs/TESTING.md#clarification-follow-ups) describe how to test a satellite.

## Error replies are short but details appear elsewhere

Caught Assist conversation failures produce a fixed short reply, and their failure logs record only the failure stage, the exception class, the retry or reauthentication decision, and the integration filename and line. Model-generated replies, text already streamed, Home Assistant tool results, and errors raised by Home Assistant itself can still contain details. A request for troubleshooting is still allowed. AI Task errors and logs are unchanged and can contain additional details. Review every diagnostic file before you share it. See [issue #63](https://github.com/itsreverence/ha-codex-assist/issues/63).

## The response times out

Codex Assist allows a long streaming read, but the backend, network, proxy, or Home Assistant pipeline can still fail. Retry once only if the error looks temporary. Reauthenticate for authentication failures, and stop retrying quota or unsupported-feature errors.

## An older version is installed

On the Marketplace, updates appear under **Settings → Updates**. Install the update there and restart Home Assistant. If no update appears yet, try again later.

On HACS, open HACS, find Codex Assist, and select its three-dot menu, then **Update information**. Confirm the release version, download the update, and restart Home Assistant. Updating information alone does not install the new version.

## Share diagnostics safely

Diagnostic exports redact tokens and every agent's configured prompt. Other settings, such as the model and the hosted-search setting, stay visible, and your stored settings are unchanged. The redaction does not cover backups or general Home Assistant logs. Review every file before you share it.

## Where to report issues

Open a GitHub issue for normal bugs. Include the Home Assistant version, the Codex Assist version, the selected model, the failing feature, and redacted logs.

Do not post tokens, cookies, device codes, private URLs, config entries, or unredacted screenshots. For sensitive reports, follow the [security policy](https://github.com/itsreverence/ha-codex-assist/blob/main/SECURITY.md).

## Older upgrade problems

### Setup fails after updating to Home Assistant 2026.10

Codex Assist versions before `0.4.7` fail to load the conversation agent and AI Task entity on Home Assistant 2026.10. The logs may mention that `homeassistant.helpers.llm` has no attribute `to_openapi` or `convert`.

Update to Codex Assist `0.4.7` or newer through the Marketplace or HACS and restart Home Assistant. You can keep your existing sign-in and settings. See [issue #46](https://github.com/itsreverence/ha-codex-assist/issues/46).

### Setup or tool handling fails after updating to Home Assistant 2026.9

Codex Assist 0.4.3 can fail with `No module named 'voluptuous_openapi'`, followed by `Platform codex_assist.ai_task not found`. Installing the old library alone can leave Assist failing with `'_Unsupported' object is not iterable`.

Update to Codex Assist `0.4.4` or newer through the Marketplace or HACS and restart Home Assistant Core. You can keep the existing integration, sign-in, and settings. If you edited the manifest by hand as a workaround, download the integration again to restore the release files before you restart.

Home Assistant 2026.9 changed its schema converter. The fix uses the converter that pairs with Home Assistant's serializer for both Assist tools and structured AI Tasks. It does not require downgrading Home Assistant or installing Python packages by hand. See [issue #33](https://github.com/itsreverence/ha-codex-assist/issues/33).
