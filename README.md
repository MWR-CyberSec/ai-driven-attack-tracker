# AI-Driven Attack Tracker

A repository that tracks information and indicators of compromise (IOCs) associated with AI-driven attack frameworks reported in use by threat actors, such as ARTEX and CyberStrikeAI.

The goal is to consolidate scattered, publicly available IOCs into a single, easy-to-consume resource for defenders, threat hunters, and researchers.

## Contents

- [IP Addresses](#ip-addresses)
- [User Agents](#user-agents)
- [Usage](#usage)
- [Disclaimer](#disclaimer)

## IP Addresses

**File:** [`ai-driven-framework-ip-addresses.txt`](ai-driven-framework-ip-addresses.txt)

This file lists IP addresses associated with AI-driven attack frameworks. It is compiled from various publicly available sources and aims to serve as a single, consolidated list.

**Format:** one IP address per line.

**Raw file:** https://raw.githubusercontent.com/MWR-CyberSec/ai-driven-attack-tracker/main/ai-driven-framework-ip-addresses.txt

### Sources

The list is built from public sources, including but not limited to:

- [Vision ARTEX feed](https://vision-artex-feed.web.app/)
- [ThreatBook ARTEX feed](https://threatbook.io/hubfs/Feeds/ARTEX.txt)
- [ThreatBook CSAI (CyberStrikeAI) feed](https://threatbook.io/hubfs/Feeds/CSAI.txt)
- VirusTotal comments by `drb_ra`
- [ThreatFox IOC Database](https://threatfox.abuse.ch/)

## User Agents

**File:** [`ai-driven-framework-user-agents.txt`](ai-driven-framework-user-agents.txt)

This file lists user agent strings observed in connection with AI-driven attack frameworks. It is compiled from publicly available sources, research, and investigations and aims to serve as a single, consolidated list.

**Format:** one user agent string per line.

**Raw file:** https://raw.githubusercontent.com/MWR-CyberSec/ai-driven-attack-tracker/main/ai-driven-framework-user-agents.txt

### Sources

User agents are drawn from public reporting and research, including but not limited to the sources listed above, as well as independent research and investigations.

- [ThreatDefence: ARTEX Agentic Attack Framework: Detection and Hunting](https://threatdefence.com/article/artex-agentic-attack-framework-detection-hunting)

> **Note:** User agents are easily spoofed, and some may match legitimate or generic software. They are best used as one signal among several rather than as a standalone indicator.

## Usage

- **Detection and hunting:** Use the indicators to search firewall, proxy, DNS, EDR, and web server logs. Correlate user agents with other signals such as source IP, request patterns, and timing.
- **Enrichment:** Use the indicators to enrich alerts and add context to investigations.
- **Blocking:** Review before blocking. IP addresses may be shared or reassigned, and user agents are easily spoofed. See the [disclaimer](#disclaimer) below.


## Disclaimer

The indicators in this repository (including IP addresses and user agents) are compiled from public sources and independent research. Attacker infrastructure and tooling change constantly, so this data should not be treated as complete, accurate, or fully up to date.

Indicators may become stale, be reassigned, or sit on shared or legitimate infrastructure (for example cloud or hosting providers). User agents can be spoofed, and some may match legitimate software. Both can lead to false positives. The presence of an indicator does not confirm malicious activity or attribute it to a specific actor or framework.

Treat these indicators as leads for investigation, not as proof. Verify findings and assess the impact before blocking, alerting, or taking any other action. The data is provided "as is", without warranty of any kind, and you use it at your own risk.
