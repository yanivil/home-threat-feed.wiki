# Troubleshooting and FAQ

## Setting up

**The gateway says "URL test failed".**
Expected. The WebUI's test uses the gateway's own `curl`, whose certificate store does not
trust GitHub's chain; the feeder daemon validates through Check Point's store and fetches the
file fine. Save the feed and check `/opt/fw1/log/ioc_feeder.elg` over SSH (`expert` mode) for a
`success` line.

**I cannot delete or edit the feed.**
An active feed cannot be deleted. Deactivate it first, then delete or edit.

**Domains in the feed are not blocked, but IPs are.**
Your devices' DNS lookups are not crossing the gateway. Give the LAN an external resolver in
DHCP (Device → Network → the LAN → DHCPv4 Settings → DNS), not the gateway's own. Then
`dig +short <a feed domain>` from a LAN device must answer `62.0.58.94`. Also block QUIC and
DoH/DoT, or browsers route around DNS entirely. Steps on [[Setting up the feed on your Spark]].

**HTTPS sites on the feed still load.**
Without SSL inspection the gateway blocks a domain through DNS only. If the device resolved
the name elsewhere (DoH, a hard-coded resolver, a cached answer) the TLS connection is not
inspected. Close the side doors as on the setup page.

**An IoT device went quiet after I changed the DNS.**
The Spark's IoT protection in Prevent mode only allows what the device's profile lists, and
lookups to `9.9.9.9` are not in it. Set IoT assets to Monitor or add their endpoints, then
reboot the device.

## Using it

**I do not have a Check Point. Can I use the feed?**
Yes. A UniFi gateway (Network 11) takes `unifi-blocklist.txt`, the feed's addresses as a
plain list, straight from the repository. Anything else: the file is plain CSV; split it by
type into one-value-per-line lists and hand them to whatever your firewall, DNS filter or
proxy refreshes from a file or URL. [[Using the feed with other gateways]] has both.

**How often does my gateway fetch the file?**
Every 30 minutes by default (IoC Feeds → Settings). A row committed at 07:45 is on your
gateway by 08:15.

**How do I know the feed is doing anything?**
Logs → filter on the feed's name. Inbound probes from feed addresses show as Anti-Bot
**Prevent** on the WAN; a LAN device reaching a feed domain shows the DNS trap answer. The
`COMMENT` in the details tells you why the row exists.

**Something legitimate is blocked.**
Open a thread in [Discussions](https://github.com/yanivil/home-threat-feed/discussions) with
the value. Meanwhile, add it to your gateway's exceptions. Rows that a reputation service stops
flagging are removed at the monthly re-check anyway.

**Can I suggest an indicator?**
Yes, in Discussions. It goes through the same reputation check as everything else; the bar
is 5 engines for an IP and 3 for a domain, URL or hash.

**Will this block my own site or service?**
Only if the reputation service flags it at the bar. Private addresses, the big vendor domains and shared
platforms as a whole are never added, and the linter refuses the hosts the system needs.

## Trusting it

**Is it safe to use a stranger's blocklist?**
Judge for yourself from [[What is in the feed]]: every row says where it came from and when
the reputation service last confirmed it, nothing is added on anyone's say-so without being marked and
re-checked, and the whole history is in the repository's commits. It is still a blocklist run
by one household for its own network: read the `COMMENT` column, keep your own exceptions, and
treat `low` confidence rows as a hint, not a verdict.

**Why does the comment never name the vendor or the news outlet?**
The rows are republished, the reports are not. The feed carries the indicator and its date,
the publishers keep their work.

**Can I see which addresses probed your network?**
The rows say `Inbound probe` and `seen in Spark logs <date>`. Nothing about the probed network
itself is in the repository, by design (D8 in [[Decisions]]).

## Running your own copy

**The daily check adds nothing, the log says "no problems" and stops.**
It stopped at the lint after a hand edit broke the file (a space around a comma, a comma in a
comment, a missing field). The log and the morning brief name the line; fix it and the next
run proceeds.

**The lookup quota ran out mid-run.**
Normal on a busy day. What was confirmed so far is committed; the rest waits for tomorrow,
and anything looked up is remembered for 30 days so it is not asked twice.

**The LaunchAgent runs but cannot read the repository.**
The program it runs needs Full Disk Access when the repository lives on an external disk. See
"Things that bit us" on [[Running your own copy]].
