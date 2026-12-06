# GrokDefender

A defensive security bot suite on Grok Bot. It detects, flags, and alerts on suspicious behavior, and can auto-fix high-confidence threats with undo.

## What it is

GrokDefender is a coordinator bot that works with specialist sub-bots for firewall, vulnerability, network, antivirus, red-team testing, alerts, and AI-agent defense (Swarm Shield and its mini-bots). It runs on Grok Bot.

It is defensive only. Alerts come first, and a human approves every change. The first public template went out on Nov 24, 2026, under the name CyberSecGrok, and was renamed GrokDefender on Nov 25.

## The bots

| Bot | Role |
| --- | --- |
| GrokDefender | Coordinator. Routes work to the specialist bots and keeps the suite's picture in one place. |
| Firewall Defense | Watches firewall posture and open ports. |
| Vulnerability Scanner | Maps installed software to known CVEs and available patches. |
| Antivirus Scanner | Checks for malware and persistence. |
| Network Scanner | Inventories devices and services on the network. |
| Swarm Shield | AI-agent defense: phishing, credential abuse, prompt-injection, and crawler watch. Its mini-bots report to it, not directly to the owner. |
| Alert Dashboard | One place for alerts, in plain language. |
| Red Team Tester | Tests the defenses in an isolated, offline lab with harmless stand-ins. |

Swarm Shield's mini-bots:

| Mini-bot | Role |
| --- | --- |
| Scan Sentinel | Watches for automated, machine-paced scanning and probing. |
| Crawler Watch | Spots AI crawlers and scrapers hitting exposed web services. |
| Cred Guard | Watches for credential stuffing and password spraying, and tracks passkey and 2FA coverage. |
| Phish Watch | Checks email for phishing, including lures to install AI tools or paste keys. Read-only. |
| Injection Guard | Checks where other AI bots read untrusted content that could steer them. |

The mini-bots cannot change firewalls, accounts, or services. They only report, and every fix still needs the owner's approval.

## How it works

The suite watches machines and the network, writes detection rules, and raises alerts when behavior looks suspicious. Specialist bots report through the coordinator. Swarm Shield rolls its mini-bot findings into one risk-sorted report. Alert Dashboard is the single place to read what was flagged.

When new attacker tools or techniques appear, the bots write or tune detections and Red Team Tester proves them in isolated, offline labs. Tests use harmless stand-ins, not real malware. Scoring is strict: an alert counts only when it ties to that test case's own process. A miss gets listed, fixed, and retested.

By default everything is alert-only. Auto-fix of high-confidence threats is a per-device, standalone opt-in after a 7-day monitor-only period, limited to the actions the owner turns on, and every action can be undone. Companion mode only detects and alerts. The optional endpoint agent is meant to run alongside whatever security products you already have, and it never disables an existing antivirus.

## Lab results

These numbers are from my labs, using harmless stand-ins in isolated, offline ranges. They are not a score for the public template, and they are not a promise that a new install will match them. Detection is not the same as blocking or prevention. Windows Defender stayed on for the Windows tests.

The latest full 110-case run is still Dec 1, 2026. Nothing later is a full rerun of that battery.

**Linux lab, Dec 1, 2026.** 110/110 detections in a single strict pass, with no retries, from 11:36 to 11:53 AM ET. That same morning the run went 99/110, then 108/110, then 110/110.

**Windows lab, Dec 1, 2026.** Windows Defender with ASR (attack surface reduction) on blocked 33/110 on its own. With the bots added, the bots alerted on 109/110. That 109 is detection, not 109 blocks. The one miss was A36.

## Limitations

These results came from offline labs with harmless stand-ins, not from real malware or a live incident. Detection is not prevention. Your results will depend on your setup.

Open misses I am still tracking:

- **W02, process hollowing.** A loader-style stand-in that left nothing in the Windows logs. Still open.
- **A36.** The one miss in the Dec 1 Windows 110-case run. It was a process looking up its own information, which is hard to tell apart from normal activity. Still open.
- **Active Directory decoy misses.** After log collection was wired up, a standard AD battery was 8/8 detected (alert-only). A tougher decoy-backed run had 10 detected, 4 missed, and 5 not run. The misses included browsing an open share for a passwords file, reading a saved auto-logon password, and a logon to a stale or shared account that was not flagged on its own.
- **W04, Dec 5.** A new-technique stand-in that only echoed a bypass-style command pattern and ran a read-only logging query, with no actual tampering. The detection rules look for real tampering, so this item is still open and has not been re-proven.

Finding my own misses before an attacker does is the point of the testing.

## Get started

Use the latest template: [https://x.ai/bot/tnAbNnwVeU9oSTrnetxww](https://x.ai/bot/tnAbNnwVeU9oSTrnetxww)

Open the link in Grok Bot, copy the template, and the first chat walks you through setting up the specialist bots. It asks for your approval before turning detections on.

It can run standalone or alongside your current security products. There is no security-vendor contract, just a Grok Bot plan.

## Write-up

I wrote up the Linux lab result, the path to it, and the open misses in this X Article: [How I got 110/110 detections in my Linux lab in one week using Grok Bot](https://x.com/Goonie4Life/status/2129540334417764827).

## Author

Nathan ([@Goonie4Life](https://x.com/Goonie4Life) on X).
