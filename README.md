# AI-Driven Attack Tracker
A repository that tracks information and indicators of compromise (IOCs) associated with AI-driven attack frameworks currently being used by threat actors, such as ARTEX and CyberStrikeAI.

The goal is to consolidate scattered, publicly available IOCs into a single, easy-to-consume resource for defenders, threat hunters, and researchers.

## Content
- IP Addresses
- Usage
- Disclaimer


## IP Addresses 
**File: (ai-driven-framework-ip-addresses.txt)**

This file lists IP addresses that have been identified as hosting AI-driven attack frameworks. It is compiled from various publicly available sources and aims to serve as a single, consolidated list.

### Sources
The list is built from public sources, including but not limited to:
- [Vision ARTEX feed](https://vision-artex-feed.web.app/)
- [ThreatBook ARTEX feed](https://threatbook.io/hubfs/Feeds/ARTEX.txt)
- [ThreatBook CSAI feed](https://threatbook.io/hubfs/Feeds/CSAI.txt)
- VirusTotal comments by `drb_ra`
- [ThreatFox IOC Database](https://threatfox.abuse.ch/)

## Usage
 
- **Detection and hunting:** Use the list to search firewall, proxy, DNS, EDR, and web server logs for connections to or from the listed IPs.
- **Enrichment:** Use it to enrich alerts and add context to investigations.
- **Blocking:** Review before blocking. See the disclaimer below, as IP addresses are often short-lived or shared.

## Disclaimer
Attacker infrastructure changes constantly, so this list of IP addresses should not be treated as complete or fully up to date. Entries may become stale, be reassigned, or sit on shared or legitimate infrastructure (for example cloud or hosting providers), which can lead to false positives.

Any detections based on these IP addresses should be investigated further and findings verified before action is taken. The data is provided as is, without warranty of any kind.
