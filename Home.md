# Codex Assist Wiki

Codex Assist lets Home Assistant Assist and AI Task use OpenAI Codex / ChatGPT through Codex-style device-code sign-in. Device control stays inside Home Assistant's normal exposed-entity safety model.

## Start here

Read these in order for a first setup.

1. [Installation](Installation) takes you through the Marketplace or HACS, device-code sign-in, your Assist pipeline, and a first safe request.
2. [Safe Entity Exposure](Safe-Entity-Exposure) shows how to expose one entity, what leaves Home Assistant, and what to keep unexposed.
3. [Features and Options](Features-and-Options) covers Assist, hosted web search, AI Task with a data-task example, image generation, and every agent and AI Task setting.
4. [Choosing a Model](Choosing-a-Model) explains how the model list is found, what shows when discovery fails, and what to do when a saved model stops working.

## When something goes wrong

- [Troubleshooting](Troubleshooting) covers sign-in, Assist setup, control, search, AI Task, and older upgrade problems.
- [Compatibility and Limitations](Compatibility-and-Limitations) lists current support boundaries and upstream Codex caveats.
- [Screenshots and UI Tour](Screenshots-and-UI-Tour) has two example screenshots, one of them from an older version.

## Support

- For setup and usage questions, start with this wiki and the repository [support guide](https://github.com/itsreverence/ha-codex-assist/blob/main/SUPPORT.md).
- For bugs and feature requests, use the repository [issue forms](https://github.com/itsreverence/ha-codex-assist/issues/new/choose).
- For vulnerabilities or exposed credentials, follow the [security policy](https://github.com/itsreverence/ha-codex-assist/blob/main/SECURITY.md). Do not post sensitive details publicly.

## Canonical project docs

These documents stay in the repository because they are versioned with the code and reviewed in pull requests.

- [README](https://github.com/itsreverence/ha-codex-assist#readme) gives the short install and feature overview.
- [Security Policy](https://github.com/itsreverence/ha-codex-assist/blob/main/SECURITY.md) defines the security and data boundaries.
- [Architecture](https://github.com/itsreverence/ha-codex-assist/blob/main/docs/ARCHITECTURE.md) explains the implementation flow.
- [Contributing](https://github.com/itsreverence/ha-codex-assist/blob/main/CONTRIBUTING.md) covers development and pull requests.
- [Testing](https://github.com/itsreverence/ha-codex-assist/blob/main/docs/TESTING.md) covers local and Home Assistant verification.
- [Releasing](https://github.com/itsreverence/ha-codex-assist/blob/main/docs/RELEASING.md) is the maintainer release checklist.

Use this wiki as the user manual. Use the repository docs as the source for behavior tied to the code.
