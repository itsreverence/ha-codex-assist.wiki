# Safe Entity Exposure

Codex Assist does not bypass Home Assistant safety controls. It routes control through Home Assistant's Assist LLM API, so the practical boundary is the list of entities you expose to Assist. This page shows how to expose a first entity and how to widen the list in small steps.

## What exposing an entity shares

Every Assist request sends your message and the instructions Home Assistant builds for the model to OpenAI's Codex service, whether or not hosted web search is on. Those instructions include an overview of the entities you have exposed. In Home Assistant 2026.10 the overview has each entity's names, areas, and aliases, and current states are sent only when the model asks for them. Other versions can differ. Entities you have not exposed are not described.

Exposing an entity therefore does two things. The model can read it, and its name and area leave your network. Expose only what you are comfortable sharing.

This boundary holds for agents that use the default **Device control** tools. Since 0.7.0, an agent can also be given Home Assistant's admin-only **Home Assistant** tools, which reach entities you have not exposed, or tools from an MCP server. See [Home Assistant tools](Features-and-Options#home-assistant-tools) before you widen an agent's tools. The [security policy](https://github.com/itsreverence/ha-codex-assist/blob/main/SECURITY.md) has the full data boundaries.

## Expose one harmless entity

Home Assistant's guide to [exposing entities to Assist](https://www.home-assistant.io/voice_control/voice_remote_expose_devices/) is the authority on these screens. In short:

1. Go to **Settings → Voice assistants**.
2. Open the **Expose** tab.
3. To change an entity that is already listed, select it. In the pop-up, turn on **Assist** only.
4. To add an entity that is not listed, select **Expose entities** and choose the entity. Home Assistant's guide says this button exposes to all assistants, so open the entity afterward and turn off any assistant you do not use.

Good first entities are:

- one desk lamp or one common-room light
- a read-only sensor, such as a temperature sensor
- a test helper or a switch that controls nothing important

Give the entity a clear name or alias in Home Assistant. Assist matches on it, and the model sees it.

## Widen the list in steps

Do not expose every entity at once. Add entities in small groups and test between them.

1. Expose one light and ask about it. Turn it on and off from Assist.
2. Expose the read-only sensors you want to ask about, for example the ones in one room.
3. Expose more lights and switches whose failure would not surprise anyone.
4. Review the **Expose** tab now and then, and remove what you no longer need.

## Entities to keep unexposed

Keep these unexposed unless you deliberately want an AI agent to read or control them:

- locks
- alarms
- garage doors
- covers and gates
- water shutoff valves
- security cameras and security controls
- HVAC modes or setpoints that could create safety or cost issues
- scripts, scenes, buttons, or switches that trigger broad automations
- anything that could surprise the people you live with

If in doubt, leave the entity unexposed. This list matches the [security policy](https://github.com/itsreverence/ha-codex-assist/blob/main/SECURITY.md#entity-exposure-guidance).

## If control does not work

Check these before you assume the model failed:

- Is the target entity exposed to Assist?
- Does your Assist pipeline use Codex Assist as its conversation agent? See [Installation](Installation#choose-codex-assist-in-your-pipeline).
- Is the entity name or alias clear enough?
- Does the entity work from the normal Home Assistant UI?

[Troubleshooting](Troubleshooting) covers the other failures.
