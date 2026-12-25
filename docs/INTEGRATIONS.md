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

## Outside code

No outside code is imported. Home gets its own KLAP client, with OpenSSL for the cryptography.

| Source | License | Use |
| --- | --- | --- |
| [cB-Sigma/tplink](https://github.com/cB-Sigma/tplink), Go | Apache-2.0 | Audited at 0.4.0. Not a part of Home. A test partner for the KLAP client |
| [tapo](https://github.com/mihai-dinculescu/tapo), Rust | MIT | First reference for TPAP in step 6 |
| [python-kasa](https://github.com/python-kasa/python-kasa), Python | GPL-3.0-or-later | Behavior is compared. No code may be copied |
| [rs-matter](https://docs.rs/crate/rs-matter/0.3.0), Rust | Apache-2.0 | Looked at again in step 7 |

| Document control | Value |
| --- | --- |
| Status | Planning |
| Internal document revision | rev.2 |
| External document version | 1.0.0 |
| Last edited | 2026-12-25T21:01:53+00:00 |
