<img src="docs/design/icon.svg" width="96" alt="GoreeCloud Home icon: a wall switch with a lit house on it">

# GoreeCloud Home

**My home answers to me.**

A private smart home system that runs in your own house, keeps working when the internet is down, and can tell you why something happened. It starts with Kasa smart plugs.

It is free and open source. There are no ads, trackers or paid features, and AI is optional and off.

> **Planning.** This repository holds documents and drawings only. There is no application code, build or release yet.

| House View | Why | Rehearse | One plug |
| --- | --- | --- | --- |
| <img src="docs/design/home.png" width="190" alt="A drawn house with two lit rooms, above a list of four switches"> | <img src="docs/design/why.png" width="190" alt="A lamp turned on because the sun went down, with each cause in order"> | <img src="docs/design/rehearse.png" width="190" alt="A new rule and what it would have done on each day of last week"> | <img src="docs/design/one-plug.png" width="190" alt="One plug with its switch, timer and connection details"> |

These are drawings, not screenshots. Rooms and names are examples.

## What will set it apart

| | |
| --- | --- |
| **Why** | Every change shows its cause in plain words |
| **Rehearse** | A new rule is tried against last week before it goes live |
| **Firmware Guard** | Warns before a plug's update could end local control |
| **Unplugged Test** | Proves what still works without the internet |
| **My Hand Wins** | A manual change pauses the rules for that device |
| **House View** | Your rooms as one drawn house. A tap switches a room |
| **Pocket Control** | The phone switches plugs directly when the hub is down |

## How it will be built

| Part | Technology |
| --- | --- |
| Hub, drivers and `gc-home` | [Codi](https://github.com/GoreeCloud/codi), on Linux |
| Android app | Kotlin and Jetpack Compose |
| Web app | SvelteKit |
| Linux app | Qt Quick |
| Design | [GoreeCloud UI](https://github.com/GoreeCloud/gc-ui) |

## Find your way around

- [Roadmap](docs/ROADMAP.md)
- [Planned features](docs/PLANNED%20FEATURES.md) and [implemented features](docs/IMPLEMENTED%20FEATURES.md)
- [Architecture](docs/ARCHITECTURE.md)
- [Integrations](docs/INTEGRATIONS.md)
- [Competitive objectives](docs/COMPETITIVE-OBJECTIVES.md)
- [Security and privacy](SECURITY.md)
- [Changelogs](docs/CHANGELOGS.md)

## Running your own

Your Home will use your own machine, names, keys and accounts. No GoreeCloud address, account or key is a default, and it sends nothing to GoreeCloud.

## License

[Apache-2.0](LICENSE) for source and documents. The icon, the drawings and the GoreeCloud names are not covered by it. No outside code is included yet.

Kasa, Tapo and TP-Link are names of TP-Link. GoreeCloud Home is not connected with or approved by TP-Link, Home Assistant, Google or Apple.

| Document control | Value |
| --- | --- |
| Status | Planning |
| Internal document revision | rev.1 |
| External document version | 1.0.0 |
| Last edited | 2026-12-25T19:57:14+00:00 |
