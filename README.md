# AI-Driven Attack Tracker

A repository that tracks information and indicators of compromise (IOCs) associated with AI-driven attack frameworks reported in use by threat actors, such as ARTEX and CyberStrikeAI.

The goal is to consolidate scattered, publicly available IOCs into a single, easy-to-consume resource for defenders, threat hunters, and researchers.

## Contents

- [IP Addresses](#ip-addresses)
- [User Agents](#user-agents)
- [Indicators of Compromise](#indicators-of-compromise)
- [ATT&CK Tactics](#attck-tactics)
- [ATT&CK Techniques](#attck-techniques)
- [AI Tradecraft Themes](#ai-tradecraft-themes)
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

## Indicators of Compromise
 
**File:** [`ai-indicators-of-compromise.csv`](ai-indicators-of-compromise.csv)
 
This file lists IP addresses, domains, URLs, and email addresses associated with AI-driven attack activity. Unlike the plain IP address list above, each indicator includes its role (such as C2 server, egress proxy, or payload hosting), a confidence level, a recommended action, related MITRE ATT&CK techniques, and a short description.
 
**Format:** CSV with a header row, one indicator per row. `files_observed` is the number of analysed files in which the indicator appeared.
 
**Raw file:** https://raw.githubusercontent.com/MWR-CyberSec/ai-driven-attack-tracker/main/ai-indicators-of-compromise.csv
 
> **Note:** The `indicator` column contains live values. Use `indicator_defanged` when sharing indicators in reports, tickets, or email. Rows with a confidence of `context` are legitimate services abused by the tooling. Use these for hunting and do not block them outright.

## ATT&CK Tactics
 
**File:** [`ai-tactics.csv`](ai-tactics.csv)
 
This file summarises the analysed activity by MITRE ATT&CK tactic. It shows how often each tactic was observed, how many distinct techniques were seen, and which techniques were most common. Use it for a quick view of where AI-driven activity is concentrated and where to prioritise detection coverage.
 
**Format:** CSV with a header row, one tactic per row.
 
**Raw file:** https://raw.githubusercontent.com/MWR-CyberSec/ai-driven-attack-tracker/main/ai-tactics.csv
 
> **Note:** A file can map to more than one tactic, so the percentages do not add up to 100%.
 
## ATT&CK Techniques
 
**File:** [`ai-ttps.csv`](ai-ttps.csv)
 
This file ranks the MITRE ATT&CK techniques and sub-techniques observed, with file counts, related mitigations and detection strategies, and links to the ATT&CK website. The 60 most frequently observed techniques also include a description of how they were used, detection opportunities, and recommended mitigations.
 
**Format:** CSV with a header row, one technique per row. Multiple detection and mitigation entries within a field are generally separated by `|`.
 
**Raw file:** https://raw.githubusercontent.com/MWR-CyberSec/ai-driven-attack-tracker/main/ai-ttps.csv
 
> **Note:** Counts include files classed as malicious and as suspicious, shown separately in `n_malicious` and `n_suspicious`. They reflect the files analysed, not how common a technique is across all threat activity.
 
## AI Tradecraft Themes
 
**File:** [`ai-tradecraft-themes.csv`](ai-tradecraft-themes.csv)
 
This file describes 16 recurring themes in how threat actors use AI agents, such as reconnaissance, credential theft, modular skill libraries, execution coercion, and skill or plugin poisoning. It covers AI-specific behaviour that ATT&CK technique mappings alone may not fully capture. Each theme includes a definition, a summary, the implications for defenders, defensive advice, and example behaviours.
 
**Format:** CSV with a header row, one theme per row. Defensive advice entries are separated by `|` and example behaviours by `||`.
 
**Raw file:** https://raw.githubusercontent.com/MWR-CyberSec/ai-driven-attack-tracker/main/ai-tradecraft-themes.csv
 
> **Note:** A file can match more than one theme, so the percentages do not add up to 100%.

## Usage

- **Detection and hunting:** Use the indicators to search firewall, proxy, DNS, EDR, and web server logs. Correlate user agents with other signals such as source IP, request patterns, and timing.
- **Enrichment:** Use the indicators to enrich alerts and add context to investigations.
- **Blocking:** Review before blocking. IP addresses may be shared or reassigned, and user agents are easily spoofed. See the [disclaimer](#disclaimer) below.


## Disclaimer

The indicators in this repository (including IP addresses and user agents) are compiled from public sources and independent research. Attacker infrastructure and tooling change constantly, so this data should not be treated as complete, accurate, or fully up to date.

Indicators may become stale, be reassigned, or sit on shared or legitimate infrastructure (for example cloud or hosting providers). User agents can be spoofed, and some may match legitimate software. Both can lead to false positives. The presence of an indicator does not confirm malicious activity or attribute it to a specific actor or framework.

Treat these indicators as leads for investigation, not as proof. Verify findings and assess the impact before blocking, alerting, or taking any other action. The data is provided "as is", without warranty of any kind, and you use it at your own risk.
