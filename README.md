# 🛡️NICOLAI KISIKOF THREAT BLOCKLIST

```text

              T H R E A T   B L O C K L I S T
        Real attacks. Real servers. Real blocklist.
```

> **Collected from the battlefield, not from theory.**
> A community-ready IP threat blocklist built from malicious traffic observed on real production web servers.

---

## 🔥 What is this?

The **NICOLAI KISIKOF Threat Blocklist** contains IP addresses and networks that have been detected during suspicious or malicious activity against production Linux web servers.

The list focuses on **high-confidence threats** such as:

* 🔎 aggressive vulnerability & web scanners
* 💉 SQL injection attempts
* 🐚 webshell & exploit probing
* 📂 sensitive-file enumeration
* 🤖 automated attack bots
* 🚨 repeated malicious HTTP requests
* 🛡️ sources blocked by WebShield/security rules

The goal is simple:

```text
     INTERNET
         │
         ▼
   ┌───────────┐
   │ FIREWALL  │
   └─────┬─────┘
         │
    Known threat?
         │
      ┌──┴──┐
      │ YES │ ───────────────► DROP ✖
      └─────┘
         │ NO
         ▼
   ┌───────────┐
   │ WEB SERVER│
   └───────────┘
```

## 🎯 High Confidence Only

This is intentionally **not** a list of every IP that ever generated a `404`, made a strange request or came from a particular country.

The public list is intended to contain addresses associated with actual security detections.

```text
Geo blocking ................. ❌
Trusted / Allow lists ........ ❌
Normal crawlers .............. ❌
Random 404 requests .......... ❌
Private / internal networks .. ❌

Security scanner detections .. ✅
WebShield blocks ............. ✅
Exploit attempts ............. ✅
High-confidence threats ...... ✅
```

This approach helps reduce unnecessary **false positives**.

---

## ⚡ Quick Usage with ipset + iptables

The blocklist uses a simple format:

```text
1.2.3.4
5.6.7.8
10.20.30.0/24
```

One IPv4 address or CIDR network per line.

Example:

```bash
ipset create be_root_threats hash:net family inet -exist

while read -r ip; do
    [[ -z "$ip" || "$ip" =~ ^# ]] && continue
    ipset add be_root_threats "$ip" -exist
done < high-confidence.txt

iptables -C INPUT \
    -m set --match-set be_root_threats src \
    -j DROP 2>/dev/null || \
iptables -I INPUT 1 \
    -m set --match-set be_root_threats src \
    -j DROP
```

Check the result:

```bash
ipset list be_root_threats
```

And watch known sources hit the wall.

```text
ATTACKER
   │
   │  malicious request
   ▼
╔══════════════════════════════╗
║   BE-ROOT THREAT BLOCKLIST   ║
╚══════════════╤═══════════════╝
               │
               X
             DROP
               X
               │
          ACCESS DENIED
```

---

## 📡 Where does the data come from?

Entries are collected from security mechanisms running on production Linux web infrastructure, including custom WebShield rules, web-server attack detection, scanner detection and automated blocking systems.

Before publication, entries are filtered and deduplicated.

**No trusted IPs, private networks or allowlists are intentionally published.**

---

## ⚠️ Disclaimer

IP addresses can change ownership, compromised systems can be cleaned and dynamic addresses can be reassigned.

Therefore:

> **Never blindly trust any third-party blocklist.**

Review the list and test it against your own environment before deploying it to production.

Use at your own risk.

---

## 🤝 Contributing

Found a false positive or have additional evidence about an IP?

Open an issue or submit a pull request.

Useful information includes:

```text
IP / Network:
Attack type:
Timestamp:
Target service:
Relevant log excerpt:
```

Please **never publish passwords, authentication tokens, customer information or other sensitive log data.**

---

## 🛡️ 

```text
        ┌─────────────────────────────┐
        │   OBSERVE → DETECT → BLOCK  │
        │          → SHARE            │
        └─────────────────────────────┘
```

**Protect your server. Share intelligence. Make automated attacks more expensive.**

⭐ If this blocklist helps protect your infrastructure, consider starring the repository.
