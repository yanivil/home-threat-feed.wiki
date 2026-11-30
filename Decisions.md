# Decisions

Every design decision is written down with its date, the alternatives, the reasoning and what
came of it, in
[docs/system-design.md](https://github.com/yanivil/home-threat-feed/blob/main/docs/system-design.md#4-decisions).
One line each here.

| | Decision | Why |
|---|---|---|
| **D1** | The repository stays on an external disk; the launchd jobs run the Command Line Tools' `Python.app`, which holds Full Disk Access. | The disk has the space for 180 days of logs; the jobs must read it unattended. |
| **D2** | FileVault stays on. After a power cut the Mac waits at the unlock screen and the jobs catch up once unlocked. | A stolen disk must not hand over the logs of a home network. |
| **D3** | Raw gateway logs are kept 180 days, compressed after 7. | Long enough to answer "when did this address first appear"; small enough to never think about. |
| **D4** | Domains and URLs are re-verified every 180 days; IPs every 60. | Addresses are re-leased within weeks; domains drop and get re-registered on a scale of months. |
| **D5** | Rows added without a reputation check join the re-check clock after 90 days; an IP seen probing this network runs a longer clock from its last sighting. | A probe is first-hand evidence, and the engine count for a scanner decays while the scanning goes on. |
| **D6** | Alerts, the morning brief and additions by hand go through a Telegram bot serving one private chat. | The phone is where the owner is; the chat is also the audit trail. |
| **D7** | A news agent (daily until 2026-11-30, then weekly on Sundays: D15): Claude reads the week's public reporting, the project's code filters, a reputation service admits. | Home-relevant indicators appear in reporting days before they appear in a home's own logs; the model proposes, the code and the reputation service decide. |
| **D8** | The public repository names nothing of the network it protects, lints the feed before every commit and pins its workflow by commit. | A feed for friends must be public; the network behind it must not be. |
| **D9** | The daily check spends its lookups inbound sources first, then the 40 busiest outbound addresses, then names collapsed into families. | A day's logs ask for six times the free quota; the order decides whether the feed ever reaches the attackers. |

Open items and their status are at the end of the same document.
