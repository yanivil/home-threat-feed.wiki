# Using the feed with other gateways

The feed is a plain CSV at a stable URL. It was built for a Check Point Spark, but nothing in
it is Check Point-only except the header line and the `PRODUCT` column, which every other
product can ignore.

```
https://raw.githubusercontent.com/yanivil/home-threat-feed/main/spark-ioc-feed.csv
```

## What you get

Seven columns, comma-separated, no quoting, one indicator per row, header line starting with
`#`. The two columns everybody needs:

| Column 2, `VALUE` | Column 3, `TYPE` |
|---|---|
| `185.1.2.7` | `IP` |
| `185.1.2.0-185.1.2.255` | `IP Range` (first and last address, inclusive) |
| `cloud.g-drive.cam` | `Domain` |
| `https://bad.example/x` | `URL` |
| `44d88612fea8a8f36de82e1278abb02f` | `MD5`, also `SHA1`, `SHA256` |

Column 4, `CONFIDENCE`, follows the number of engines that flag it (`high` 10+, `medium` 5 to 9,
`low` below) and is worth filtering on. Column 7, `COMMENT`, never holds a comma, so a split
on commas is safe. [[What is in the feed]] explains the rest.

## Check Point

Any Quantum, Spark or Harmony product with **IoC Feeds** takes the CSV as it is:
[[Setting up the feed on your Spark]].

## UniFi (Ubiquiti)

A UniFi gateway on **Network 11.0.83 or later** (UniFi OS 6.0.10 or later) refreshes a
Network List from a URL, but the URL must return nothing but addresses. This repository
publishes exactly that, rendered from the CSV by GitHub within a minute of every change:
every `IP` row and every `IP Range` row as CIDR, IPv4, one per line, no comments.

```
https://raw.githubusercontent.com/yanivil/home-threat-feed/main/unifi-blocklist.txt
```

1. **Networks → Network Lists → Create New**: Type **IP**, Source **Dynamic**, paste the
   URL, refresh every **24 hours**. The gateway alerts you when a refresh fails.
2. **Firewall policies** (zone-based), action **Block**, placed above any allow rule for the
   same traffic:
   - External → Internal, the list as **source**
   - External → Gateway, the list as **source**
   - Internal → External, the list as **destination**
3. After the first refresh, Network Lists shows the entry count (about 490 today).

> [!NOTE]
> Domains, URLs and hashes are not in this list. A UniFi firewall matches a domain list by
> the addresses the names resolve to, which also hits legitimate sites on shared hosting and
> CDNs; use a DNS filter for the feed's domains instead (below). The menu names come from
> vendor guides for Network 11, not from Ubiquiti's own documentation, so expect small
> differences between versions.

## Everything that takes "one entry per line"

Most firewalls, DNS filters and proxies refresh a list of one value per line from a URL or a
file: external dynamic lists, threat feeds, URL-table aliases, address lists, blocklists.
Split the CSV by type and give each product the lists it understands.

In a shell (macOS, Linux, a router with `curl` and `awk`):

```bash
URL=https://raw.githubusercontent.com/yanivil/home-threat-feed/main/spark-ioc-feed.csv
curl -fsSL "$URL" > feed.csv
awk -F, '$3=="IP"       {print $2}' feed.csv > ips.txt
awk -F, '$3=="IP Range" {print $2}' feed.csv > ip-ranges.txt
awk -F, '$3=="Domain"   {print $2}' feed.csv > domains.txt
awk -F, '$3=="URL"      {print $2}' feed.csv > urls.txt
awk -F, '$3 ~ /^(MD5|SHA1|SHA256)$/ {print $2}' feed.csv > hashes.txt
```

Only the rows the engines were surest about:

```bash
awk -F, '$3=="Domain" && $4=="high" {print $2}' feed.csv > domains-high.txt
```

Ranges as CIDR, for products that want `a.b.c.d/nn`:

```bash
python3 - <<'EOF'
import csv, ipaddress
for row in csv.reader(open("feed.csv")):
    if row and row[2] == "IP Range":
        start, end = row[1].split("-")
        for net in ipaddress.summarize_address_range(ipaddress.ip_address(start), ipaddress.ip_address(end)):
            print(net)
EOF
```

Everything in one Python script (any OS, nothing to install):

```python
import csv, urllib.request
URL = "https://raw.githubusercontent.com/yanivil/home-threat-feed/main/spark-ioc-feed.csv"
text = urllib.request.urlopen(URL).read().decode()
lists = {}
for row in csv.reader(text.splitlines()):
    if row and not row[0].startswith("#"):
        lists.setdefault(row[2], []).append(row[1])
for kind, values in lists.items():
    with open(kind.lower().replace(" ", "-") + ".txt", "w") as f:
        f.write("\n".join(values) + "\n")
```

Run it from cron or a scheduled task every hour or so and point your product at the files.
The feed changes a few times a day; fetching more often than every 30 minutes gains nothing.

| Your product wants | Give it |
|---|---|
| IP blocklist, address list, external IP feed | `unifi-blocklist.txt` straight from the repository (addresses and CIDR ranges, IPv4), or your own `ips.txt` plus `ip-ranges.txt` |
| domain blocklist, DNS filter (Pi-hole, AdGuard Home and the like) | `domains.txt` |
| URL filter, proxy blocklist | `urls.txt` |
| file-hash blocklist (endpoint or mail security) | `hashes.txt` |

> [!NOTE]
> Of the pre-split lists, only the IP one (`unifi-blocklist.txt` above) is published so far.
> A domain, URL or hash list at a stable URL is a small addition: say which product would use
> it in the [poll in Discussions](https://github.com/yanivil/home-threat-feed/discussions/7).

## Two things to know before you block

- **Domains are blocked on the name**, so the product must see the DNS lookup or the hostname.
  Devices that resolve over DoH or a hard-coded resolver walk around a DNS filter; block QUIC
  and DoH/DoT on the way out if your product can. [[Setting up the feed on your Spark]], step 4,
  lists the resolvers worth blocking on any gateway.
- **Keep your own exceptions.** The rows are checked and re-checked, but a wrong `low`
  confidence IP can break a service you use. Start with `high` only if you want to be careful,
  and tell us about a false positive in Discussions.
