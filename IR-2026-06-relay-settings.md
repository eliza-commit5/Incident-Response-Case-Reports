# IR-2026-06: Protection relay settings changed at two substations

> **Training exercise, fictional data.** Ridgeline Electric & Fiber, Harlow Relay Services, their systems, accounts and people are invented. Addresses use reserved documentation ranges, and the file hash was made up for the exercise. Unlike earlier exercises, this one set its own dates and time zone: all times are US Eastern.

| | |
|---|---|
| **Organization** | Ridgeline Electric & Fiber (fictional electric and fiber utility) |
| **Incident window** | Wednesday 6 January 2027 (phishing) to Tuesday 12 January 2027 (response) |
| **Detected** | Tuesday 12 January, 1:20 PM, when a relay engineer found Substation 12's settings didn't match the approved file |
| **Severity** | Critical: protection weakened on three feeders at two substations; relay settings for all 18 substations and the grid network diagram stolen |
| **Status at end of exercise** | Contained, settings restored and tested. Line crew still held; persistence search and closure open |
| **My role** | Technical lead: investigation, scope, evidence, analyst tasks and containment recommendations. A separate incident controller owned approvals, leadership updates and outside notifications |

## 1. Summary

An engineer at Harlow Relay Services, a contractor, typed their password into a fake sign-in page on 6 January. Two days later, their contractor account, ctr-hale, installed a service called RelayAssist on ENG-WS07, the only engineering workstation set up with the relay software and approved settings. The workstation started talking to an outside address, 198.51.100[.]77, seven minutes later. Early on Monday 11 January, RelayAssist was also installed on HIST02, the server that stores grid data, which sent 40 MB out: the relay settings for all 18 substations and the grid network diagram.

At 12:52 PM on Tuesday 12 January, someone using relayadmin, an account shared by nine engineers on 60 relays, changed both feeders at Substation 12 from ENG-WS07: the trip level went from 600 to 6,000 amps, and ground fault protection was turned off. Six minutes later, one feeder at Substation 3 was changed the same way. Power stayed normal, but those feeders would no longer have tripped properly on a fault.

A relay engineer spotted the mismatch at 1:20 PM. A line crew was due to start work on one of the Substation 12 feeders at 2:00 PM; I had them stood down. The outside address was blocked at every firewall and ENG-WS07 isolated at 1:36 PM, a clean spare laptop was sent to the substation, and both substations' evidence was saved before their approved settings were restored and tested. The other 16 substations matched the approved file.

**Impact:** protection weakened for about 1 hour 45 minutes at Substation 12 and up to about 2 hours 40 minutes at Substation 3, with no fault, outage or injury reported. Relay settings for 18 substations and the grid network diagram stolen. Line work delayed by at least 1 hour 45 minutes.

## 2. Scope

| Asset or account | What it is | How it was involved | State at end of exercise |
|---|---|---|---|
| ENG-WS07 | Engineering workstation in the grid network; the only one set up with the relay software and approved settings | RelayAssist installed; used to change the relays | Isolated 1:36 PM, left powered on; memory and disk imaged |
| HIST02 | Server that stores grid data | RelayAssist installed; sent 40 MB out | RelayAssist removed; memory and disk imaged |
| Substation 12 relay | Protects two feeders | Both feeders changed | Evidence saved; approved settings restored and tested 2:36 PM |
| Substation 3 relay | Protects feeders | One feeder changed | Evidence saved; restored and tested 3:40 PM |
| Other 16 substations | Relays | None found | Match the approved file |
| relayadmin | Shared by nine engineers, on 60 relays at 18 substations | Used to make the changes | Credential renewal and session end ordered 3:46 PM |
| ctr-hale | Contractor account, Harlow Relay Services | Stolen by phishing; used to install RelayAssist | Reset and sessions ended 3:44 PM |

**Data:** relay settings for all 18 substations and the grid network diagram, sent from HIST02 on 11 January.

## 3. Timeline

| Date and time | Source | Event |
|---|---|---|
| Wed 6 Jan | Vendor manager | Harlow's engineer types their password into a fake sign-in page. |
| Fri 8 Jan, 4:05 PM | ENG-WS07 logs | ctr-hale installs the RelayAssist service on ENG-WS07. |
| Fri 8 Jan, 4:12 PM | Firewall logs | ENG-WS07 first connects to 198.51.100[.]77. |
| Mon 11 Jan, 2:05 to 2:31 AM | Firewall logs | HIST02 connects to the same address twice. |
| Mon 11 Jan, 2:09 AM | HIST02 logs | RelayAssist installed on HIST02. |
| Mon 11 Jan, 2:20 AM | Analyst | HIST02 sends out 40 MB: relay settings for all 18 substations and the grid network diagram. |
| Tue 12 Jan, 12:31 PM | Analyst | ENG-WS07 opens a connection to 198.51.100[.]77 that stays open. |
| 12:52 PM | Relay event log | relayadmin, from ENG-WS07, changes both feeders at Substation 12: trip level raised from 600 to 6,000 amps, ground fault protection turned off. |
| 12:58 PM | ENG-WS07 logs | Relay software connects to Substation 3. One feeder changed the same way. |
| 1:20 PM | Relay engineer | Settings at Substation 12 don't match the approved file. Power is normal. **Detection.** |
| 1:20 PM | Control room | A line crew is due to start on one of the Substation 12 feeders at 2:00 PM. |
| 1:25 to 1:29 PM | Analyst, relay engineer | Outside address, HIST02 and RelayAssist identified. Cost of isolating ENG-WS07 and disabling relayadmin explained. |
| 1:36 PM | Network team | Address blocked at every firewall. ENG-WS07 isolated. **Containment.** |
| 1:37 PM | Relay engineer | Clean spare laptop leaves the main office for Substation 12. |
| 1:41 PM | Analyst | RelayAssist removed from ENG-WS07 and HIST02, files deleted. Not found elsewhere. |
| 1:48 PM | Control room | Crew stood down on my order. |
| 2:19 PM | Relay engineer | Substation 12 settings and relay event log saved before any change. The log holds 512 events and isn't forwarded anywhere. |
| 2:24 PM | Analyst | Memory and disk imaging running on ENG-WS07 and HIST02. |
| 2:36 PM | Relay engineer | Approved settings restored at Substation 12. Both feeders tested. |
| 3:40 PM | Relay engineer | Substation 3 evidence saved, settings restored and tested. The other 16 substations match the approved file. |
| 3:42 PM | Analyst | Images complete. RelayAssist recovered from HIST02's disk by file carving; hash matches. Nothing recovered from ENG-WS07. |
| 3:44 PM | Vendor manager | Harlow says only that account was hit and its supplied software was untouched. ctr-hale reset and sessions ended. |
| 3:46 PM | Technical lead | Crew still held. relayadmin credential renewal and session end ordered. |

## 4. Technical findings

| # | Finding | Evidence | Confidence |
|---|---|---|---|
| F1 | The contractor account ctr-hale was stolen by phishing and used to install RelayAssist on ENG-WS07. | Vendor manager; ENG-WS07 logs, 8 Jan 4:05 PM | High |
| F2 | RelayAssist is the intruder's remote access tool: it ran as a service, called out to 198.51.100[.]77 on port 443 every 60 seconds, and was on ENG-WS07 and HIST02 only. | Firewall logs; service on both hosts; not found elsewhere | High |
| F3 | Relay settings for all 18 substations and the grid network diagram were stolen from HIST02, a day before the relays were changed. | 40 MB outbound, 11 Jan 2:20 AM | High |
| F4 | The changes would have stopped three feeders tripping properly on a fault: trip level raised tenfold and ground fault protection turned off. | Relay event log; Substation 3 relay | High |
| F5 | The changes were made with the shared relayadmin account, so the relay logs can't tell which person or session was used. | Relay event log | High |
| F6 | The intruder had access for about four days, from 8 to 12 January, before acting on the relays. | First RelayAssist install and first outside connection, 8 Jan | High |
| F7 | Removing RelayAssist before imaging cost evidence: the file could be carved back from HIST02's disk, but nothing was recovered from ENG-WS07. | Removal at 1:41 PM; imaging from 2:24 PM | High |
| F8 | The relay event log holds only 512 events and isn't forwarded, so older relay activity can be overwritten. | Relay engineer, 2:19 PM | High |

**Not established during the exercise:**

- How ctr-hale reached ENG-WS07, and whether MFA was in place
- How the attacker got the relayadmin password, and how they moved from ENG-WS07 to HIST02
- What happened on ENG-WS07 between 8 and 12 January
- Whether relayadmin was changed on all 60 relays, and when
- When the crew was cleared to start
- Results of the final persistence search, and closure
- Who the attacker was and what they intended

## 5. Root cause and entry point

**Entry point:** phishing against a contractor. Harlow's engineer typed their password into a fake sign-in page, and the attacker used their account, ctr-hale, to reach ENG-WS07.

**Is this a supply chain attack?** In part. It came through a third-party vendor's access, so it fits the broader idea of supply chain risk and ATT&CK's Trusted Relationship technique. It isn't a textbook supply chain compromise: the vendor's software and updates weren't tampered with (Harlow confirmed its supplied software was untouched). The vendor's account was the way in.

**Contributing causes:**
- A contractor account could reach the grid network's only relay engineering workstation and install software on it.
- ENG-WS07 and HIST02 in the grid network could connect out to the internet.
- relayadmin was one password shared by nine engineers across 60 relays, so stealing it once gave control of every relay.
- Relay settings were checked against the approved file by hand, not monitored, so the change was found by an engineer, not an alert.

## 6. Containment, eradication and recovery

### Decision log

My questions and orders as technical lead, in order. Wording is cleaned up; what was ordered is unchanged. In order 5, "jumplists" was a slip for "runlists", corrected below.

| # | Order or question | Why | Outcome |
|---|---|---|---|
| 1 | "Can we confirm what the outside address belongs to? Can we isolate this workstation? Can we disable the shared account relayadmin? What do we lose if we do these? Are there any new services or programs running on this workstation that aren't approved? Do we see connections to this IP anywhere else in our network?" | On a grid system, find out what containment would cost before ordering it, and scope the outside address across the network. | Address, HIST02 and RelayAssist identified; cost of isolating ENG-WS07 and disabling relayadmin explained (1:25 to 1:29 PM). |
| 2 | "Block this IP address from every device on our network. Remove the malicious service and make sure it isn't on any other machines; if it is, remove it. Isolate the engineering workstation and get someone to that spare machine as soon as possible." | Cut the attacker's channel and source, and get a clean way to reach the relays. | Address blocked and ENG-WS07 isolated (1:36 PM); spare laptop on its way (1:37 PM); RelayAssist removed from both hosts (1:41 PM). |
| 3 | "Pass along to the crew that they need to wait until we have secure control back to the relays. I'd rather the work be a bit late than risk the safety of a crew member." | Workers on a feeder with protection turned off could be hurt by a fault that doesn't trip. | Crew stood down (1:48 PM). |
| 4 | "We need to first extract all evidence of the changes made on each machine, and note when and what changes were made. We need all forensic evidence preserved. Only then are you cleared to make the changes." | Restoring the settings first would overwrite the record of what the attacker did. | Substation 12 settings and event log saved (2:19 PM); imaging started (2:24 PM); then settings restored and tested (2:36 PM). |
| 5 | "No. We need to confirm all substations are good. Scan for any unapproved settings on all substations. Retrieve the RelayAssist file from the trash to analyze. It was deleted but can still be forensically restored through file carving. If need be, set it aside and I can rebuild the file by hand from its runlists with Sumuri. We need that information. Reset the password on this contractor's accounts and revoke all sessions. Is this a supply chain attack? What do we know about this contractor? Did they recently click on a malicious email? We need to know what data was sent out from HIST02. And verify no changes were made at Substation 3, to make sure it's safe." | Don't declare the grid safe on one substation; recover the tool for analysis; close the contractor's access. | Other 16 substations matched and Substation 3 restored (3:40 PM); RelayAssist carved from HIST02, hash matches (3:42 PM); ctr-hale reset (3:44 PM). |
| 6 | "No. The control room checklist is: check all 18 substations, complete protection tests on the affected feeders, restore relay communications through the workstation, confirm no remote access or control paths remain, and have the relay engineer and control room jointly confirm operational safety. I understand they're waiting, but a death isn't worth rushing this. This is a phishing attack, but it could still fall under supply chain because it stems from a third-party vendor; it depends on how you look at it, but it isn't textbook supply chain. The relayadmin account needs its credentials renewed and sessions revoked: the attacker may still have the credentials and can get back in. We also need to scan for persistence using every indicator we can pull from the engineering workstation and HIST02, and scan the network for them." | Set clear conditions for releasing the crew; close the last access path; hunt for anything left behind. | Crew still held; relayadmin renewal ordered (3:46 PM). Open at the end of the exercise. |

On recovering the deleted file: an NTFS runlist (the data runs in a file's MFT record) lists the disk clusters that held the file, so a deleted file can be rebuilt by hand if its MFT record and clusters haven't been overwritten. That was proposed as a fallback; the recovery that worked was carving from HIST02's disk.

### Actions taken

| Action | Who | When |
|---|---|---|
| Outside address blocked at every firewall; ENG-WS07 isolated, left powered on | Network team | 1:36 PM |
| Clean spare laptop sent to Substation 12 | Relay engineer | 1:37 PM |
| RelayAssist removed from ENG-WS07 and HIST02 | Analyst | 1:41 PM |
| Line crew stood down | Control room, on my order | 1:48 PM |
| Substation 12 settings and relay event log saved | Relay engineer | 2:19 PM |
| Memory and disk imaging of ENG-WS07 and HIST02 | Analyst | 2:24 to 3:42 PM |
| Substation 12 restored and both feeders tested | Relay engineer | 2:36 PM |
| Substation 3 evidence saved, restored and tested; other 16 substations checked | Relay engineer | 3:40 PM |
| RelayAssist recovered from HIST02 by file carving | Analyst | 3:42 PM |
| ctr-hale reset and sessions ended | Vendor manager | 3:44 PM |
| relayadmin credential renewal and session end ordered | Technical lead | 3:46 PM |

### Conditions to release the crew

1. All 18 substations checked against the approved settings
2. Protection tests completed on the affected feeders
3. Relay communications restored through a clean workstation
4. No remote access or control paths left
5. Relay engineer and control room jointly confirm it's safe

### Still required before closure

1. **Entry:** find how ctr-hale reached ENG-WS07 and whether MFA was on; check whether Harlow's other staff received the phishing email.
2. **Accounts:** renew relayadmin on all 60 relays; review every contractor account with grid access.
3. **Systems:** search every host for RelayAssist, `rasvc.exe`, the hash and the 60-second beacon pattern; rebuild ENG-WS07 and HIST02 from known-good media.
4. **Data:** hand the theft of relay settings and the grid network diagram to the controller for legal and regulatory review; work out from the images what happened on ENG-WS07 between 8 and 12 January.
5. **Watch:** monitor relay settings against the approved file, relayadmin use and the outside address for at least 30 days.

## 7. Indicators of compromise

| Type | Indicator | Context |
|---|---|---|
| IP address | 198.51.100[.]77, port 443 | Rented cloud server; RelayAssist's outside address |
| Service | RelayAssist | Malicious service on ENG-WS07 and HIST02 |
| File | `C:\ProgramData\RelayAssist\rasvc.exe` | RelayAssist executable |
| SHA-256 | `b3a86d1f4a21454e6a8ed4b39976648b434bcd3a340a8f36c808a5f0567122cb` | Made up for the exercise |
| Behavior | Outbound connection every 60 seconds | Beacon to the outside address |
| Account | ctr-hale | Stolen contractor account |
| Account | relayadmin, used outside approved changes | Used to change the relays |

## 8. MITRE ATT&CK mapping

Enterprise and ICS techniques.

| Tactic | Technique | Evidence |
|---|---|---|
| Initial Access | T1566 Phishing | Fake sign-in page for the contractor |
| Initial Access | T1199 Trusted Relationship | Access through a vendor's account |
| Initial Access, Persistence | T1078 Valid Accounts | ctr-hale and relayadmin |
| Persistence | T1543.003 Create or Modify System Process: Windows Service | RelayAssist service on two hosts |
| Command and Control | T1219 Remote Access Tools | RelayAssist calling out every 60 seconds |
| Exfiltration | T1041 Exfiltration Over C2 Channel | 40 MB from HIST02 to the same address |
| Impair Process Control (ICS) | T0836 Modify Parameter | Trip level raised from 600 to 6,000 amps |
| Inhibit Response Function (ICS) | T0837 Loss of Protection | Ground fault protection turned off |

## 9. What I'd do differently

Looking back at my own calls as technical lead:

1. **Preserve before removing.** My second order had the malicious service removed, and my order to preserve evidence first came after. RelayAssist was deleted from both hosts at 1:41 PM, before imaging started at 2:24 PM. It could be carved back from HIST02, but nothing was recovered from ENG-WS07, which is where the relay changes were made. With ENG-WS07 isolated and the address blocked everywhere, the service was already cut off from the attacker, so I'd have both hosts imaged first and removed it after.
2. **Close the shared account sooner.** I asked at the start what disabling relayadmin would cost, but didn't order its credentials renewed until 3:46 PM, more than two hours after detection. The attacker had a password that controls 60 relays the whole time. Once ENG-WS07 was isolated and the spare laptop was on its way, I'd have renewed it as soon as the engineers had the new credentials for the clean laptop.
3. **Lock out the contractor as soon as the installer is known.** ctr-hale wasn't reset until 3:44 PM. As soon as we knew which account installed RelayAssist, I'd have it disabled, rather than asking about it in my fifth order.
4. **Flag the stolen data to the controller straight away.** The relay settings for every substation and the grid network diagram were taken. I asked what HIST02 sent, but didn't hand it to the controller for legal and regulatory review. For a utility that exposure matters on its own, separate from the changed relays.
5. **What I'd keep:** asking what containment costs before ordering it on a grid system, holding the crew until protection was proven, and refusing to restore the settings until the evidence was saved. Each was the right call, and I'd make them again.

## 10. Lessons learned and recommendations

| # | What happened | Recommendation | Owner |
|---|---|---|---|
| 1 | One shared password, relayadmin, controlled 60 relays at 18 substations, and the relay logs can't tell who used it. | Give each engineer their own relay account, or put relay access behind a credential vault that checks out a password per session and records who used it. | OT security and protection engineering |
| 2 | A contractor account could install software on the grid network's relay workstation. | Give vendors access only when needed and approved, with phishing-resistant MFA and monitored sessions; block software installs on engineering workstations except through change control. | OT security and vendor management |
| 3 | ENG-WS07 and HIST02 could connect to the internet. | Block internet access from the grid network, and alert on any attempt. | Network team and OT security |
| 4 | The changed settings were found by an engineer comparing by hand, about 28 minutes after the first change. | Compare relay settings with the approved file automatically and alert on any difference. | Protection engineering and security |
| 5 | The relay event log holds 512 events and isn't forwarded. | Forward relay event logs to the SIEM. | OT security |
| 6 | The malicious service was removed before the hosts were imaged. | Make "image before removing" an explicit step in the playbook for compromised engineering workstations. | Security |
| 7 | Relay settings and the grid network diagram were stolen. | Hand data exposure to the controller as soon as it's confirmed, for legal and regulatory review. | Technical lead to controller |
