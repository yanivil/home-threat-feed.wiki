# home-threat-feed

**A threat feed for home gateways, grown from what one home network actually sees.**

![Feed updated](https://img.shields.io/github/last-commit/yanivil/home-threat-feed?label=feed%20updated&color=2ea043)
![Monthly re-check](https://github.com/yanivil/home-threat-feed/actions/workflows/recheck.yml/badge.svg)
![Feed file](https://img.shields.io/github/size/yanivil/home-threat-feed/spark-ioc-feed.csv?label=spark-ioc-feed.csv)
![Python](https://img.shields.io/badge/python-3.9%2B%2C%20stdlib%20only-blue)

A Check Point Quantum Spark gateway protects a home network. It can pull a list of
addresses, domains, URLs and file hashes from a URL and block whatever is on it. This
project keeps such a list worth pulling: every candidate is checked against a reputation service
before it goes in, rows are re-verified as they age, and the list grows from three places,
the gateway's own logs, the week's public security reporting, and indicators added by hand.

The result is one CSV file in this repository. Point your gateway at it and you block
what this network has been probed from, plus what the security community reported this week.
It was built for a Check Point Spark, but the file is plain CSV: any firewall, DNS filter or
proxy that refreshes a blocklist from a URL can use it.

## The feed URL

```
https://raw.githubusercontent.com/yanivil/home-threat-feed/main/spark-ioc-feed.csv
```

For a UniFi gateway, or anything else that wants a plain IP list, the same addresses as one
IPv4 address or CIDR network per line, kept in step with the feed:

```
https://raw.githubusercontent.com/yanivil/home-threat-feed/main/unifi-blocklist.txt
```

> [!TIP]
> On a Spark: **Threat Prevention → IoC Feeds → New**, paste the first URL, Action **Prevent**.
> The gateway's own "Test" button fails on this URL and on every other one; the feed still
> loads. [[Setting up the feed on your Spark]] has the steps and the checks.
>
> On a UniFi gateway (Network 11): **Networks → Network Lists → Create New**, Type **IP**,
> Source **Dynamic**, paste the second URL, refresh every 24 hours, then three Block policies.
> [[Using the feed with other gateways]] has them.
>
> Another vendor? Split the CSV by type into one-value-per-line lists:
> [[Using the feed with other gateways]].

## How the loop closes

```mermaid
flowchart LR
    S["Spark gateway<br/>at home"] -- "security logs<br/>over syslog" --> M["A Mac on the LAN<br/>five small jobs"]
    M -- "rows the reputation service confirms" --> G[("GitHub<br/>spark-ioc-feed.csv")]
    G -- "fetched every 30 minutes" --> S
    V["Reputation service"] -. "verdicts" .-> M
    N["Public security<br/>reporting"] -. "candidates" .-> M
    M -- "alerts, a weekly report" --> T["Telegram"]
```

The gateway logs who probed it and where the LAN devices went. The Mac reads those logs,
asks the reputation service about the addresses that matter, writes the confirmed ones into the CSV and
pushes. Half an hour later the gateway pulls the file and blocks them.

## The feed in numbers

As of 2026-10-29, after ten days:

| | |
|---|---|
| Rows | 1,784 |
| By type | 858 file hashes · 485 IPs · 284 domains · 155 URLs · 2 IP ranges |
| Checked against the reputation service before admission | 670 |
| Republished from trusted vendor exports, re-checked after 90 days | 1,111 |
| Addresses that probed this very network | 106 |
| Admission bar | 5 engines for an IP, 3 for anything else |
| Re-verified | IPs after 60 days, domains and URLs after 180, hashes never |

## Start here

| If you are… | Read |
|---|---|
| A friend with a Spark who wants to use the feed | [[Setting up the feed on your Spark]], then [[Troubleshooting and FAQ]] |
| Running another firewall, a DNS filter or a proxy | [[Using the feed with other gateways]] |
| Wondering what you would be blocking | [[What is in the feed]] |
| Curious how a home network feeds itself | [[How it works]] and [[Decisions]] |
| Thinking of running the same for your own network | [[Running your own copy]] |

## Ground rules

- **Nothing goes in unverified.** The reputation service must flag a candidate at the admission bar, or
  the row says plainly that it was added without a check and gets re-checked after 90 days.
- **Nothing stays forever.** Attacker servers are re-leased within weeks, so rows are
  re-verified by age and removed once the reputation service stops flagging them.
- **Nothing the feed needs is ever blocked.** A linter refuses GitHub, Telegram, the reputation
  service and the Anthropic API, and runs before every commit.
- **Nothing private is published.** The repository names no address, host or person of the
  network it protects, and no vendor whose exports it republishes.

Questions and false positives go to the repository's
[Discussions](https://github.com/yanivil/home-threat-feed/discussions).
