# Installation

This page is the full install walkthrough. For the shortest version, use the repository [README](https://github.com/itsreverence/ha-codex-assist#quick-install).

## Requirements

- Home Assistant `2026.6.0` or newer.
- HACS installed.
- A ChatGPT account or plan with Codex access.
- A basic understanding of Home Assistant Assist exposed entities.

## Install through HACS

Codex Assist is included in HACS by default. You do not need to add its GitHub repository as a custom repository.

1. Open **HACS → Integrations** in Home Assistant.
2. Search for **Codex Assist**.
3. Open the result and select **Download**.
4. Restart Home Assistant.

If Codex Assist does not appear immediately after a release or HACS catalog change, refresh HACS data and try again later.

## Add the integration

1. Go to **Settings → Devices & services**.
2. Select **Add integration**.
3. Search for **Codex Assist**.
4. Follow the device-code sign-in flow.
5. Sign in with the ChatGPT or Codex account you want Home Assistant to use.

Before signing in, enable **ChatGPT Settings → Security → Enable device code authorization for Codex** if that option is available on your account.

Do not paste tokens, cookies, or browser session values into Home Assistant. The integration guides you through device-code sign-in.

Codex Assist supports one integration entry. If it already exists, use **Reconfigure** on that entry to sign in again or change accounts. Adding a second entry stops before device-code sign-in.

## Select Codex Assist in Assist

1. Open Home Assistant Assist pipeline settings.
2. Choose **Codex Assist** as the conversation agent for the pipeline you want to test.
3. Start with a harmless prompt:

   ```text
   What devices are exposed to you?
   ```

4. If you want to test control, use one low-impact exposed light first.

## Review the options

After device-code sign-in, choose a chat model from your account’s discovered list. New setups preselect the first model in the account’s priority order.

Open **Settings → Devices & services → Codex Assist → Configure** to choose the model, prompt, reasoning controls, hosted web search, and image-generation defaults.

Hosted web search is off by default. Leave it off until ordinary Assist requests work. See [Features and Options](Features-and-Options) for what each setting does.

## After updates

HACS integrations usually need a Home Assistant restart after installation or update. If `conversation.codex_assist` does not appear after an update, restart first, then check logs.
