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
| Internal document revision | rev.1 |
| External document version | 1.0.0 |
| Last edited | 2026-12-25T19:57:14+00:00 |
