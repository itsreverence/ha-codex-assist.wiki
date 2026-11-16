# Installation

This page takes you from nothing to a first working request. For the shortest version, see the repository [README](https://github.com/itsreverence/ha-codex-assist#quick-start).

## Requirements

- Home Assistant `2026.6.0` or newer.
- On Home Assistant `2026.11` or newer, nothing else: the built-in [Marketplace](https://www.home-assistant.io/integrations/marketplace/) installs it. On older versions, [HACS](https://www.hacs.xyz/docs/use/download/download/) installed.
- A ChatGPT account or plan with Codex access.
- Assist set up in Home Assistant. Codex Assist is a conversation agent, so you need an assistant to attach it to.

## Install

Codex Assist is in the default catalog. You do not add its GitHub repository as a custom repository.

### Home Assistant 2026.11 or newer

Home Assistant `2026.11` replaced HACS with the built-in Marketplace and moved existing HACS installs over automatically.

1. Go to **Settings → Marketplace**. The first time, read the notice and select **I understand the risks and agree**.
2. Search for **Codex Assist** and open it.
3. Select **Install**, confirm the version, and select **Install** again. A new install can usually go straight to setup without a restart. If Home Assistant asks for a restart, a repair reminds you.

### Home Assistant 2026.10 or older

1. In the Home Assistant sidebar, open **HACS**.
2. Search for **Codex Assist**. To narrow the results, select **Filters** and set **Type** to integration.
3. Open **Codex Assist** and select **Download** in the bottom-right corner.
4. Restart Home Assistant. HACS shows a pending-restart status until you do.

If Codex Assist does not appear after a new release or a catalog change, try again later. See [Using the HACS dashboard](https://www.hacs.xyz/docs/use/repositories/dashboard/) for the HACS screens.

## Sign in

Codex Assist signs in with a device code. Home Assistant shows a code, you approve it in a browser, and Home Assistant finishes the sign-in. The browser can be on any device. It does not have to be the machine that runs Home Assistant.

If sign-in does not start or the code page reports an error, device-code login may be turned off. OpenAI's [authentication guide](https://learn.chatgpt.com/docs/auth) says a personal account enables device-code login in its ChatGPT security settings, and that a workspace admin controls it through workspace permissions. Check there first.

1. Go to **Settings → Devices & services → Add integration**.
2. Search for **Codex Assist** and select it.
3. Select **Submit**. Home Assistant shows a web address and a short code.
4. On any device, open that address, sign in with the ChatGPT account you want Home Assistant to use, and enter the code within 15 minutes.
5. Return to Home Assistant and select **Submit**.
6. If Home Assistant says the code has not been approved yet, wait a few seconds and select **Submit** again. If the code has expired, select **Submit** for a new one.
7. Choose a chat model from the list. New setups preselect the first model in your account's own priority order. Select **Submit**. Setup creates a conversation agent named **Codex Assist** and an AI Task entity named **Codex Assist AI Task**.

**Codex Assist** now appears under **Settings → Devices & services**.

Home Assistant stores the sign-in. Do not paste tokens, cookies, or browser session values into Home Assistant, and do not copy them from Codex CLI, an editor, or any other tool.

Codex Assist supports one entry. If one already exists, open **Settings > Devices & services > Codex Assist**, then select **Reconfigure** from the existing integration entry's three-dot menu to sign in again or change accounts. Use the integration entry menu, not an entity's settings menu. Adding a second entry stops before sign-in. If a step fails, see [Troubleshooting](Troubleshooting#sign-in-problems).

## Choose Codex Assist in your pipeline

1. Go to **Settings → Voice assistants**.
2. Open an existing assistant, or select **Add assistant**.
3. Set **Conversation agent** to **Codex Assist**.

The integration does not change any pipeline by itself.

## Try a safe first request

1. Expose one harmless entity to Assist. A single light or a read-only sensor is a good choice. [Safe Entity Exposure](Safe-Entity-Exposure) has the steps and a list of what to leave unexposed.
2. Ask Assist about that entity by its own name. For a light named Desk lamp, ask:

   ```text
   Is the desk lamp on?
   ```

3. When that works, ask Assist to turn the light on or off, then confirm the change in the normal Home Assistant UI.

If the reply is an error or the entity cannot be found, see [Troubleshooting](Troubleshooting).

## Review the settings

Open **Settings → Devices & services → Codex Assist** and select the gear icon next to **Codex Assist** to change the conversation agent's model, prompt, reasoning controls, and hosted web search. The gear icon next to **Codex Assist AI Task** opens the AI Task's own settings, including image-generation defaults. To add another conversation agent with its own name, model, prompt, and tools, select **Add conversation agent**. [Features and Options](Features-and-Options#agent-and-ai-task-settings) explains each setting.

Hosted web search is off by default. Leave it off until ordinary Assist requests work.

## After updates

Updates need a Home Assistant restart, whether they come from the Marketplace or HACS. A HACS install needs one too. If `conversation.codex_assist` does not appear after an update, restart first, then check the logs.

To try a prerelease on the Marketplace, open **Settings → Devices & services → Marketplace**, open the Codex Assist device, enable its **Pre-release** switch entity (it is disabled by default), and turn it on. On HACS, turn on beta versions for the repository. Take a full backup first, and restore that backup to go back.

Next: [Safe Entity Exposure](Safe-Entity-Exposure).
