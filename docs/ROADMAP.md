# Roadmap

Each step ends when its gate passes, not on a date.

| Step | What gets built | Gate | Status |
| --- | --- | --- | --- |
| 0. Identity | Icon, main drawings, records, and a repository with documents only | Icon and main drawings approved | Passed, December 25, 2026 |
| 1. First switch | KLAP driver, plug simulator, and `gc-home` with on, off and status | A real HS103 switches 500 times with no wrong state, the last 100 without internet | Not started |
| 2. Hub | Devices, rooms, history, rules, API and backup | It restarts by itself after power loss. A 7-day test shows no missed or doubled rule | Not started |
| 3. Android app | Setup, House View, Rules, Activity and widgets | Tested on a real phone. Someone who did not build it sets up a lamp without help | Not started |
| 4. Signature features | Why, Rehearse, My Hand Wins, Firmware Guard and Unplugged Test | Every "done when" in the planned features passes | Not started |
| 5. Away from home | Relay, sign-in, family roles and web app | Outside access works over HTTPS, and a request without sign-in is refused | Not started |
| 6. TPAP and Candidate | TPAP login, six platform systems and a security review | It works with a simulated TPAP plug, and every Candidate check passes | Not started |
| 7. More devices | Matter, other Kasa and Tapo models, MQTT, Zigbee and Pocket Control | One real device of each type passes the driver tests | Not started |

TPAP moves to the front if TP-Link brings it to the HS103.

The test in step 2 measures how the rules behave across a week. It is not a waiting time.

## Speed targets
- A tap at home changes the plug in under 300 ms in 95 of 100 tries.
- A change made with the plug's own button shows within 3 seconds.

| Document control | Value |
| --- | --- |
| Status | Planning |
| Internal document revision | rev.1 |
| External document version | 1.0.0 |
| Last edited | 2026-12-25T19:57:14+00:00 |
