# Security and privacy

> Planned. Nothing here is implemented or tested yet.

## Rules
1. The hub opens no port to the internet. Away from home, it makes an outgoing encrypted connection to the relay.
2. Every request needs a signed-in person and a right for that action, also at home.
3. The TP-Link email and password are typed once on the hub. They never appear in logs, chat, exports, sync or readable backups. Where the login allows it, only the derived value is kept, encrypted.
4. A driver has only its own devices and passwords. It cannot read history or people.
5. Text from devices, names and web requests is data, never an instruction.
6. Heaters and other risky loads can be marked. They never turn on by a rule or from away without a confirmation.
7. A command counts as done only when the device confirms it.
8. Cryptography comes from established libraries. This project never writes its own.

9. The device login is sealed to the hub's own machine and left out of backups.
10. The relay passes encrypted traffic on unopened. Only the hub holds the key.
11. Every phone has its own key, and removing it shuts that phone out at once.

## What KLAP cannot protect
A plug that uses KLAP gives a login proof to any device on the same network that asks, and a password can be guessed from it. Use a random TP-Link password of 20 or more characters that is used nowhere else. TPAP does not have this weakness and is planned.

## Who can do what

| Role | May |
| --- | --- |
| Owner | Everything, including devices, people and updates |
| Family | Switches, scenes and their own rules |
| Child | Only chosen devices |
| Guest | Chosen devices until a set time |

## Privacy
- History can show when people are home, so it is private family data. It stays on the hub for 30 days unless changed, and can be exported or erased.
- History never goes to AI, analytics or an assistant without permission.
- Analytics are off until someone agrees, and cover only this app.
- There are no ads, trackers or paid features.

## Report a problem

Use [private vulnerability reporting](https://github.com/GoreeCloud/home/security/advisories/new). Please do not open a public issue for a security problem.

| Document control | Value |
| --- | --- |
| Status | Planning |
| Internal document revision | rev.2 |
| External document version | 1.0.0 |
| Last edited | 2026-12-25T21:01:53+00:00 |
