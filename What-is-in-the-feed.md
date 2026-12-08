# What is in the feed

`spark-ioc-feed.csv` is a Check Point custom-indicator file: one header line and one row
per indicator, seven comma-separated columns, no quoting.

```
# UNIQ-NAME,VALUE,TYPE,CONFIDENCE,SEVERITY,PRODUCT,COMMENT
confirmed-ip-3f9a1c2b7d,185.1.2.7,IP,high,high,AB,Inbound probe - confirmed 2026-10-27
confirmed-domain-381783eca4,cloud.g-drive.cam,Domain,high,high,AB,CL-STA-1178 (Iranian-nexus) - External report 2026-10-06 - confirmed 2026-10-19
trusted-sha256-9c0e4b11aa,8f3e…c21d,SHA256,high,high,AV,Stealer - External export 2026-10-22 - added unchecked 2026-10-22
```

## The columns

| Column | What it holds |
|---|---|
| `UNIQ-NAME` | `confirmed-<type>-<hash of the value>` for rows a reputation service confirmed, `trusted-<type>-<hash>` for rows added on a publisher's word. The same value always gets the same name. |
| `VALUE` | the indicator, normalised: lower-case domains and hashes, public addresses only, ranges as `a.b.c.d-a.b.c.e` |
| `TYPE` | `IP`, `IP Range`, `Domain`, `URL`, `MD5`, `SHA1`, `SHA256` |
| `CONFIDENCE` | follows the number of engines that flag it: `high` at 10 or more, `medium` at 5 to 9, `low` below. Your Threat Prevention policy decides whether low-confidence rows block or only log. |
| `SEVERITY` | always `high` |
| `PRODUCT` | `AB` (Anti-Bot) for addresses, names and URLs; `AV` (Anti-Virus) for hashes. Check Point's blade names; other products ignore the column. |
| `COMMENT` | where the row came from, and the dates the re-verification reads |

## Reading the comment

The comment is the row's provenance, newest note last:

| Note | Meaning |
|---|---|
| `confirmed 2026-10-27` | enough engines flagged it on that day to meet the admission bar. Refreshed at every re-check. |
| `Inbound probe` | the address probed the gateway that publishes this feed |
| `seen in Spark logs 2026-10-25` | and it was still probing on that day (refreshed at most monthly) |
| `News 2026-10-28 fake browser update` | named in public security reporting dated that day; the theme in plain words, never the publication |
| `External export 2026-10-22` | republished from a vendor's indicator export; the vendor is not named |
| `added unchecked 2026-10-22` | taken on the publisher's word; re-checked 90 days later |
| `CL-STA-1178 (Iranian-nexus) - External report 2026-10-06` | a label typed by hand when the row was added; the report's publisher is not named |

## Where rows come from

```mermaid
flowchart TB
    A["The gateway's own logs<br/>addresses that probed the WAN 5+ times"] --> V
    B["Public security reporting<br/>read once a day, at most 40 candidates"] --> V
    C["Indicators typed or sent by hand<br/>(a Telegram message, a text file)"] --> V
    D["Trusted vendor exports<br/>(spreadsheets, filtered)"] --> F
    V{"Reputation service<br/>5 engines for an IP<br/>3 for anything else"} -- "flagged" --> F[("spark-ioc-feed.csv")]
    V -- "clean" --> X["not added"]
    F -- "every 1st of the month" --> R["Re-check by age<br/>stale rows refreshed or removed"]
    R --> F
```

**The gateway's logs.** An outbound destination a LAN device reached is added only when 5 or
more engines flag it (marked `Outbound destination`); one flagged by fewer is reported, not
added. Either way a device talking to a flagged host is a device to look at. Inbound
sources that probed the WAN five times or more are looked up and added when the reputation service flags
them, at most 20 a run. These are the rows marked `Inbound probe`; 106 of them so far.

**Public reporting.** Once a week, on Sundays, a Claude model with web search reads the week's security
reporting for network indicators that matter to a home (consumer phishing, commodity
malware delivery and control, fake installers, scam domains). The project's own code then
drops vendor and shared-platform names, stale reports, private addresses and anything already
checked, keeps at most 40, and the reputation service admits them at the usual bar.

**By hand.** Anything the maintainer types, or sends to the project's Telegram bot, is looked
up the same way. A hand-written label goes into the comment.

**Trusted exports.** Vendor indicator exports can be republished without a lookup, labelled
`External export <date>` and `added unchecked <date>`. A filter first drops what
a blocking feed must never hold: shared hosting platforms, CDN front-end addresses, Tor
addresses, placeholders, CIDRs. These rows are re-checked after 90 days and then either become
ordinary checked rows or disappear.

## What never goes in

- Private, reserved, multicast and link-local addresses.
- Anything the system itself needs: `github.com`, `raw.githubusercontent.com`,
  `api.telegram.org`, `api.anthropic.com`, `www.virustotal.com`, or a domain covering one.
- The big vendor apexes that LAN devices reach all day (Apple, Google, Microsoft, Akamai,
  Amazon, Cloudflare and friends): looking them up would only burn quota, and blocking them
  would break the house.
- Shared platforms as an apex (`netlify.app`, `somee.com`): one tenant's abuse must not block
  the platform. An attacker's own sub-host under one is kept.
- Any value already present, including an address inside one of the `IP Range` rows.
- A vendor's name, or anything about the network that publishes the feed.

`feed_lint.py` enforces the format, the normalisation, the uniqueness and the never-block
list before every commit; a row that fails never reaches the file.

## How rows age

Rows are not expired by age. They are *re-verified* by age and removed only when the reputation service
no longer flags them above the admission bar:

| Type | Re-verified after | Removed when |
|---|---|---|
| IP | 60 days | fewer than 5 engines flag it |
| Domain, URL | 180 days | fewer than 3 engines flag it |
| MD5, SHA1, SHA256 | never | a malicious file stays malicious |
| rows added without a check | 90 days after they were added | fewer engines than the type's bar |
| IPs seen probing this network | 180 days after the last sighting, never earlier than the row's own clock | fewer than 5 engines flag it |

A GitHub Action does this on the 1st of every month and commits the result, so an expired
row leaves your gateway at its next fetch.

## The feed on 2026-10-29

| Type | Rows |
|---|---|
| SHA256 | 529 |
| IP | 485 |
| Domain | 284 |
| MD5 | 266 |
| URL | 155 |
| SHA1 | 63 |
| IP Range | 2 |
| **Total** | **1,784** |

The two ranges are internet-wide scanner networks seen sweeping the WAN, kept as `/24`
ranges plus the individual hosts that showed up in the logs.
