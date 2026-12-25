# Integrations

> Nothing is connected yet.

## GoreeCloud platform systems

| System | Role in Home | State |
| --- | --- | --- |
| GoreeCloud UI | Design, components and accessibility | Planned, step 3 |
| GoreeCloud Mesh | Assistants read devices and history. Switching needs a separate permission | Planned, step 6 |
| GoreeCloud Identity | Sign-in and family roles. A saved local session keeps the house working when Identity cannot be reached | Planned, step 5 |
| Open Sync | App preferences and layout. Never device passwords or presence | Planned, step 6 |
| Wardveil | Security events, such as an unknown device or repeated failed logins | Planned, step 6 |
| GoreeShield | Privacy controls, retention and consent | Planned, step 6 |

Each of them is optional for someone who runs a copy, except the shared design.

## Devices

| Kind | State |
| --- | --- |
| Kasa plugs over KLAP version 2 | Planned, step 1 |
| Older Kasa plugs over the open protocol | Planned. Off unless allowed, because it has no login |
| Kasa and Tapo over TPAP | Planned, step 6, or sooner if needed |
| Matter, MQTT and Zigbee | Planned, step 7 |

## Outside code that is being looked at

| Source | License | What it covers | Decision |
| --- | --- | --- | --- |
| [cB-Sigma/tplink](https://pkg.go.dev/github.com/cB-Sigma/tplink), Go | Apache-2.0 | Open protocol, KLAP 1 and 2, TPAP | First candidate. Its author lists checks against real devices as not done. Needs a full audit |
| [tapo](https://docs.rs/crate/tapo/latest), Rust | MIT | KLAP and TPAP for Tapo devices | Second reference |
| [python-kasa](https://github.com/python-kasa/python-kasa), Python | GPL-3.0-or-later | The most proven. TPAP waits in [pull request 1592](https://github.com/python-kasa/python-kasa/pull/1592) | Compare behavior only. No code may be copied |
| [rs-matter](https://docs.rs/crate/rs-matter/0.3.0), Rust | Apache-2.0 | Matter | Look at it again in step 7 |

| Document control | Value |
| --- | --- |
| Status | Planning |
| Internal document revision | rev.1 |
| External document version | 1.0.0 |
| Last edited | 2026-12-25T19:57:14+00:00 |
