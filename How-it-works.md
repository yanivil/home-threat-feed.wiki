# How it works

One gateway, one always-on Mac on the LAN, one public repository, and four small jobs.
Everything is Python 3.9 standard library, no packages, about 600 unit tests.

```mermaid
flowchart TB
    subgraph home["At home"]
        S["Spark gateway"]
        subgraph mac["Mac on the LAN (launchd)"]
            R["syslog_receiver.py<br/>always on · UDP 5514"]
            D["daily_check.sh<br/>07:30"]
            NJ["news_check.sh<br/>Sundays 06:30"]
            B["telegram_bot.py<br/>always on"]
        end
    end
    G[("GitHub<br/>spark-ioc-feed.csv")]
    A["GitHub Actions<br/>1st of the month"]
    RS["Reputation service"]
    CL["Claude<br/>web search + fetch"]
    TG["Telegram"]

    S -- "security logs" --> R
    R -- "one file per day" --> D
    R -- "today's file, live" --> B
    D -- "probing addresses" --> RS
    NJ -- "reads the week's reporting" --> CL
    NJ -- "candidates" --> RS
    B -- "indicators you send" --> RS
    RS -- "flagged rows" --> G
    G -- "fetched every 30 min" --> S
    A -- "re-check stale rows" --> RS
    A -- "refresh or remove" --> G
    D -- "morning brief" --> TG
    B -- "alerts, notes" --> TG
```

## The four jobs

| Job | When | What it does |
|---|---|---|
| **Syslog receiver** | always | Listens for the gateway's logs on UDP 5514, keeps only the gateway's datagrams, re-joins the entries the gateway splits, writes one line per entry to one file per day. Logs older than 7 days are compressed, older than 180 removed. |
| **Daily check** | 07:30 | Takes the feed lock, pulls, lints the feed, reads the last two days of logs, runs the candidates through a reputation lookup in a fixed order, appends the confirmed rows, lints again, commits and pushes, then sends the morning brief to Telegram. |
| **News check** | Sundays 06:30 | Asks Claude (with web search and web fetch) for the network indicators the week's public reporting names for home networks, filters the answer in code, looks up at most 40 with the reputation service, commits what is confirmed. Its verdicts go to its own cache so they never mute the daily check. |
| **Telegram bot** | always | Alerts on the gateway's Threat Prevention actions as they happen (capped, with a short note on the attacker), answers `/who`, and adds indicators sent to it after a reputation lookup, one commit each. Only the owner's chat is served. |

Plus the **monthly re-check** on GitHub Actions, which re-verifies rows by age and rewrites
the file in place, and the `vt_check.py` command for additions by hand.

## A day in the life

| Time | What happens |
|---|---|
| all day | the receiver writes the gateway's logs; the bot watches today's file and alerts within seconds of a Threat Prevention action |
| 06:30 (Sundays) | the weekly news check runs, about 15 minutes end to end |
| 07:30 | the daily check runs; the morning brief arrives on Telegram when it is done |
| every 30 min | the gateway pulls the feed |
| 1st of the month, 03:17 UTC | the re-check on GitHub Actions |

## Spending 500 lookups a day

The reputation service's free key allows 4 lookups a minute and 500 a day. A full day of a home
gateway's logs holds thousands of distinct destinations, so the daily check spends its share
in the order that pays:

1. **Inbound sources** that probed the WAN five times or more, at most 20. These are
   attacker-side; blocking them costs nothing.
2. **The 40 busiest outbound addresses** seen three times or more.
3. **Outbound names**, minus the well-known vendor domains, where three or more hosts under
   one apex count as one lookup of the apex.

| Share | Lookups |
|---|---|
| daily check | 400 |
| news check | 40 |
| bot and runs by hand | 60 |

Anything looked up is remembered for 30 days (3 days for news candidates) and not looked up
again. What does not fit waits for another day.

## Rules every path obeys

- **One admission bar.** 5 engines for an IP (hosting addresses collect a few hits just for
  sitting on a busy provider, and a wrongly blocked IP breaks more than a wrong domain), 3 for
  anything else.
- **One duplicate check.** Every writer reads the feed first and skips values already there,
  case-insensitively, including an address inside an `IP Range` row.
- **One linter.** `feed_lint.py` runs before every commit, in every job and in the Action. It
  holds the header exactly, every field filled, every value normalised, no value twice, no
  hidden character, and none of the hosts the system needs.
- **One lock.** The jobs that write the feed take a lock around pull → write → push, wait up
  to twenty minutes for each other and take over a lock older than three hours.
- **Outbound is reported, not added.** A LAN device reaching a flagged host is a device to
  look at; the brief and the alerts say which device.
- **Secrets stay in the Keychain.** API keys and the bot token are read from the macOS login
  Keychain; nothing in the repository holds one, and the public repository names nothing of
  the network it protects.

## Why these pieces

The design decisions, each with its date, reasoning and outcome, are in
[docs/system-design.md](https://github.com/yanivil/home-threat-feed/blob/main/docs/system-design.md);
[[Decisions]] lists them in one line each. The operator's manual is the
[README](https://github.com/yanivil/home-threat-feed#readme).
