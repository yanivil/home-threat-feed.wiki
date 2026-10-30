# Running your own copy

You do not need any of this to *use* the feed; that is [[Setting up the feed on your Spark]].
This page is for running the whole loop for your own network: your gateway's logs, your
reputation-service key, your repository.

## What you need

| | Required | Notes |
|---|---|---|
| A Check Point Spark, locally managed | yes | it must be able to send its security logs as syslog to a host on the LAN; the log parser knows the Spark's format, another vendor's gateway would need its own |
| An always-on Mac on the LAN | yes | the jobs are macOS `launchd` agents; the Python is portable, the scheduling is not |
| Python 3.9 or newer | yes | standard library only, nothing to install |
| A GitHub account and a fork of this repository | yes | the gateway pulls the raw file from your fork |
| An API key for the reputation service | yes | the free tier (500 lookups a day) is what the budgets are built around |
| A Telegram bot token and your chat id | optional | alerts, the morning brief, additions from your phone |
| An Anthropic API key | optional | the news check and the attacker notes in alerts |

## In this order

1. **Fork** the repository and give the fork a `REPUTATION_API_KEY` Actions secret
   (Settings → Secrets and variables → Actions). The monthly re-check does nothing without it.
2. **Clone** the fork on the Mac and run the tests: `python3 -m unittest`.
3. **Put the keys in the login Keychain** under the service name `spark-ioc-feed`; the README
   section [Daily check on this Mac](https://github.com/yanivil/home-threat-feed#daily-check-on-this-mac)
   names the items. The scripts read an environment variable first and the Keychain second,
   so nothing ever needs to be typed into a file.
4. **Install the syslog receiver** LaunchAgent, then point the gateway at it: Logs → syslog
   server, the Mac's LAN address, UDP 5514. Within a minute `syslog/spark-<today>.log` fills.
   See [Mining the gateway's own logs](https://github.com/yanivil/home-threat-feed#mining-the-gateways-own-logs).
5. **Run the daily check once by hand** with `--dry-run`, read what it would add, then install
   its LaunchAgent (07:30).
6. **Point your gateway at your fork's raw URL**, as on [[Setting up the feed on your Spark]].
7. Optionally the **Telegram bot**
   ([Telegram](https://github.com/yanivil/home-threat-feed#telegram-alerts-the-morning-brief-and-sending-indicators))
   and the **news check**
   ([News agent](https://github.com/yanivil/home-threat-feed#news-agent-indicators-from-the-weeks-public-reporting)).

> [!IMPORTANT]
> Your fork is public too. Before the first push, read
> [D8 in the design doc](https://github.com/yanivil/home-threat-feed/blob/main/docs/system-design.md#4-decisions):
> the linter, the stand-in addresses in tests and docs, and the pinned workflow exist so that
> nothing about your own network, and no secret, ever lands in the repository.

## Things that bit us

- **Full Disk Access.** On an external disk, `launchd` jobs can only read the repository when
  the program they run (the Command Line Tools' `Python.app`) has Full Disk Access. See D1.
- **FileVault and power cuts.** A Mac with FileVault on waits at the unlock screen after a power
  cut; the jobs catch up once someone unlocks it. We kept FileVault. See D2.
- **The quota is the design.** The gateway's logs alone would ask for 2,400 lookups a day
  against a budget of 400. The order in which the daily check spends them (inbound first) is
  the difference between a feed that grows and one that never reaches the attackers. See D9.
- **IoT devices and external DNS.** Switching the LAN's DNS to an external resolver can put
  IoT devices outside the Spark's per-device profile. Keep them on Monitor. See the setup page.

## Keeping it yours

The feed name in the gateway, the LaunchAgent labels, the Keychain service and the CSV file
name all still say `spark-ioc-feed`; they are internal names and nothing depends on the
repository's name. Rename them or not, as you like.
