# Setting up the feed on your Spark

Written for a locally managed Check Point Quantum Spark (tested on a 1595 running
R82.00.11). Ten minutes, no command line needed for the feed itself. A different vendor?
[[Using the feed with other gateways]].

## 1. Add the feed

**Threat Prevention → IoC Feeds → New**

| Field | Value |
|---|---|
| Feed name | anything, e.g. `home-threat-feed` |
| Resource | `https://raw.githubusercontent.com/yanivil/home-threat-feed/main/spark-ioc-feed.csv` |
| Action | **Prevent** |
| Transport | Https |

Leave the column mapping alone: the file carries the gateway's own header line, so the
seven columns are read as named.

> [!WARNING]
> **The "Test" button says "URL test failed". Ignore it.** The WebUI test uses the gateway's
> own `curl`, whose certificate store trusts neither GitHub's chain nor the usual mirrors'.
> The feeder daemon that does the real fetching validates through Check Point's own store
> and loads the file fine. Save the feed anyway.

The gateway fetches the file every 30 minutes (IoC Feeds → Settings changes the interval).

## 2. Check that it loaded

The honest answer lives in the gateway's log, not in the dialog. Over SSH:

```bash
ssh admin@192.168.1.1
expert
grep -i "home-threat-feed\|success" /opt/fw1/log/ioc_feeder.elg | tail
```

A line ending in `success` for your feed name means the file was fetched and parsed.
If you forward the gateway's logs to a syslog server, the same event arrives as
`External IOC - Fetch succeeded`.

## 3. Make domains work over HTTPS

Without SSL inspection the gateway cannot read what is inside a TLS connection. It blocks a
feed **domain** by answering the device's **DNS lookup** with a trap address, so the lookup
has to cross the gateway instead of ending at the gateway's own resolver:

**Device → Network → each LAN → DHCPv4 Settings → DNS → "Use the following IP addresses"**,
and give an external resolver, e.g. `9.9.9.9` and `149.112.112.112` (Quad9).

Then, from any device on the LAN:

```bash
dig +short cloud.g-drive.cam
```

A feed domain must answer `62.0.58.94`, the Anti-Bot DNS trap. If it answers anything else,
the lookups are not crossing the gateway yet.

What each indicator type does once it loads:

| Type | Enforced by | Blocks |
|---|---|---|
| IP, IP Range | Anti-Bot | connections in both directions; the WAN probes show as **Prevent** in the logs |
| Domain, URL | Anti-Bot | the HTTP `Host` header and DNS lookups that cross the gateway (the TLS SNI is not used) |
| MD5, SHA1, SHA256 | Anti-Virus | the file on plain-HTTP downloads |

## 4. Close the side doors

Devices have three ways around DNS-based blocking. Add outgoing firewall rules above the
cleanup rule:

1. **QUIC** (UDP 443): block the `QUIC` service, otherwise HTTP/3 skips inspection.
2. **DNS over HTTPS and TLS**: block the `DoH` application, a custom TCP 853 service, and URL
   entries for the public resolvers (`dns.google`, `cloudflare-dns.com`, `one.one.one.one`,
   `mozilla.cloudflare-dns.com`, `dns.quad9.net`, `doh.opendns.com`, `dns.nextdns.io`,
   `dns.adguard.com`). A browser whose DoH is blocked falls back to the system resolver.
3. **NetBIOS and SMB to the Internet**: the `NetBios` group, `microsoft-ds-udp` and a custom
   TCP 445 service. Windows leaks these outward; nothing legitimate needs them on the WAN.

## 5. Watch your IoT devices for a day

> [!IMPORTANT]
> The Spark's **IoT protection in Prevent mode** only allows what Check Point's per-device
> profile lists. After the DNS change, a robot vacuum's lookups to `9.9.9.9` and its cloud
> session fell outside its profile and were dropped silently for 36 hours.

Keep IoT assets on **Monitor**, or add their real endpoints to the profile. A device that has
gone quiet usually comes back after a reboot; its boot shows in the logs as a burst of NTP.

## 6. Done

You will see the feed's hits under **Logs** with the indicator name you chose and, in the
details, the row's `UNIQ-NAME` and `COMMENT`: the comment tells you where the row came from
and when a reputation service last confirmed it. [[What is in the feed]] explains how to read it.

Something off? [[Troubleshooting and FAQ]].
