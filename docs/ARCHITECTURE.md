# Architecture

> Planned. Nothing here is built.

## The parts

| Part | Runs on | Job |
| --- | --- | --- |
| Hub | A Linux machine at home | Devices and rooms, rules, history, access and the API |
| Kasa driver | Beside the hub, as its own process | Talks to the plugs. If it fails, the hub and other drivers keep running |
| Apps and `gc-home` | Phones, browsers and computers | Speak to the hub over the home network |
| Relay | A server on the internet | Passes messages when someone is away. It stores nothing, and the hub calls out to it |

The hub must be at home, because the plugs answer only on the home network. If the relay or the internet fails, everything at home keeps working.

## Data model

| Record | Holds |
| --- | --- |
| Home, room | Names, order and drawing |
| Device | A stable ID, model, room, what it can do and any safety mark |
| Connection | Address, login type, firmware and last answer. Kept apart from the device, so a replaced plug keeps its rules |
| State | Wanted state, reported state and the time it was checked |
| Event | What changed, when, and its cause |
| Rule | Trigger, conditions, actions, version and whether it is a draft |
| Person, role | An account and what it may do |

Wanted and reported state are separate, so an app never shows "on" before the plug confirms it. Data is kept in SQLite. Rules and settings export as readable files.

## Rules engine
- One clock decides when a rule is due. After a restart, each missed rule is either run once or skipped, as the rule says. It never runs twice.
- Sunrise and sunset are worked out on the hub.
- Daylight saving time is tested: a rule at a time that happens twice runs once, and one at a time that is skipped runs at the next minute that exists.
- Rehearse uses the same engine with recorded events and no driver, so it cannot reach a real plug.

## Kasa logins

| Login | Plan |
| --- | --- |
| KLAP version 2 | First |
| Open protocol, port 9999 | Off unless allowed |
| TPAP | Built before it is needed |

The KLAP client follows five rules:

1. Only the owner's account and version 2. No blank login and no older one.
2. The plug proves itself first. The hub answers only then.
3. An answer with a wrong signature, length or number is thrown away, and the state becomes unknown.
4. No redirects. Every answer has a size and a time limit.
5. A switch command that got no clear answer is followed by a question for the real state, not by a guess.

An HS103 can switch, control its light, and report how long it has been on and its signal. It cannot measure electricity, so Home never shows a made-up number.

TP-Link moved some devices from KLAP to TPAP by a firmware update in November 2026, and other smart home software lost control of them. That is why TPAP and Firmware Guard are part of the plan from the start.

| Document control | Value |
| --- | --- |
| Status | Planning |
| Internal document revision | rev.2 |
| External document version | 1.0.0 |
| Last edited | 2026-12-25T21:01:53+00:00 |
