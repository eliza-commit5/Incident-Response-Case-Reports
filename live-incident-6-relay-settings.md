# Live incident 6: Changed relay settings at two substations

Source material for a full incident report. **Training exercise, fictional data.** Follow the same rules and outline as `ir-scenario-pack.md`: don't invent evidence, and report gaps as unknown.

**Setting:** Ridgeline Electric & Fiber. Tuesday, January 12, 2027. All times are US Eastern. These dates and the time zone were part of the exercise. El was technical lead; a separate controller handled approvals.

## Systems and accounts

| Name | What it is | Involvement |
|---|---|---|
| ENG-WS07 | Engineering workstation in the grid network, the only one set up with the relay software and approved settings | RelayAssist installed; used to change relay settings; isolated 1:36 PM, left powered on |
| HIST02 | Server that stores grid data | RelayAssist installed; sent 40 MB out |
| Substation 12 relay | Protects two feeders | Settings changed on both feeders; restored and tested |
| Substation 3 relay | Protects feeders | Settings changed on one feeder; restored and tested |
| relayadmin | Account shared by nine engineers, on 60 relays at 18 substations | Used to make the changes |
| ctr-hale | Contractor account, Harlow Relay Services | Stolen by phishing; used to install RelayAssist |

## Timeline

| Date and time | Source | Event |
|---|---|---|
| Wed Jan 6 | Vendor manager | Harlow's engineer Hale typed their password into a fake sign-in page. |
| Fri Jan 8, 4:05 PM | ENG-WS07 logs | ctr-hale installs the RelayAssist service on ENG-WS07. |
| Fri Jan 8, 4:12 PM | Firewall logs | ENG-WS07 first connects to 198.51.100[.]77. |
| Mon Jan 11, 2:05 to 2:31 AM | Firewall logs | HIST02 connects to the same address twice. |
| Mon Jan 11, 2:09 AM | HIST02 logs | RelayAssist installed on HIST02. |
| Mon Jan 11, 2:20 AM | Analyst | HIST02 sends out 40 MB: relay settings for all 18 substations and the grid network diagram. |
| Tue Jan 12, 12:31 PM | Analyst | ENG-WS07 opens a connection to 198.51.100[.]77 that stays open. |
| 12:52 PM | Relay event log | relayadmin, from ENG-WS07, changes both feeders at Substation 12: trip level raised from 600 to 6,000 amps, ground fault protection turned off. |
| 12:58 PM | ENG-WS07 logs | Relay software connects to Substation 3. One feeder changed the same way. |
| 1:20 PM | Relay engineer | Reports settings at Substation 12 don't match the approved file. Power is normal. **Detection.** |
| 1:20 PM | Control room | A line crew is due to start on one of the Substation 12 feeders at 2:00 PM. |
| 1:25 to 1:29 PM | Analyst, relay engineer | Outside address, HIST02 and RelayAssist identified. Cost of isolating ENG-WS07 and disabling relayadmin explained. |
| 1:36 PM | Network team | Address blocked at every firewall. ENG-WS07 isolated. |
| 1:37 PM | Relay engineer | Clean spare laptop leaves the main office for Substation 12. |
| 1:41 PM | Analyst | RelayAssist removed from ENG-WS07 and HIST02, files deleted. Not found elsewhere. |
| 1:48 PM | Control room | Crew stood down on El's order. |
| 2:19 PM | Relay engineer | Substation 12 settings and relay event log saved before any change. The log holds 512 events and is not forwarded. |
| 2:24 PM | Analyst | Memory and disk imaging running on ENG-WS07 and HIST02. |
| 2:36 PM | Relay engineer | Approved settings restored at Substation 12. Both feeders tested. |
| 3:40 PM | Relay engineer | Substation 3 evidence saved, settings restored and tested. The other 16 substations match the approved file. |
| 3:42 PM | Analyst | Images complete. RelayAssist recovered from HIST02's disk by file carving, hash matches. Nothing recovered from ENG-WS07. |
| 3:44 PM | Vendor manager | Harlow says only that account was hit and its supplied software was untouched. ctr-hale reset and sessions ended. |
| 3:46 PM | El | Crew still held. Orders relayadmin credentials renewed and sessions ended. |

## El's questions and orders, exactly as typed

1. "Can we confirm what the outside address belongs to? Can we isolate this workstation? Can we disable the shared account relayadmin? What do we lose if we do these? Are there any new services or programs running on this workstation that is not approved? Do we see connections to this IP anywhere else in our network?"
2. "Block this IP address from every device on our network. Remove the malicious service and make sure it is not on any other machines. If it is, remove it. Isolate the ENG WS and get someone to that spare machine asap."
3. "Pass along to the crew that they need to wait until we have secure control back to the relays. Id rather work be a bit late then risk the safety of a crew member."
4. "We need to first extract all evidence and changes that have been made on each machine and not when and what changes were made. We need all forensic evidence rpeserved. Only then are you cleared to make the changes."
5. "No. We need to confirm all substations are good. Scan for any unapproved settings on all substations. Retrieve the RelayAssist file from the trash to analyze. It deleted but can still forensically be restored through file carving. If need be, set to the side and I can recover the file bit by bit by repairing its hex from the jumplists manualy with Sumuri. We need that information. We need to reset the password on this contractors accounts and revoke all sessions. Is this a supply chain attack? What do we know about this contractor? Did they recently click on a maliscious email? We need to know what data was sent out on Hist02. And verify no changes made to sub 3 to make sure it is safe"
6. "No. The control room list is check all 18 substations, protection tests need to be complated on the affected feeders, relay comms restored through ws, confirm no remote paths access or control remains, relaty eng and control room jointly need to confirm operational safety. I understand theyre waiting but a death is not worth rushing this. This is a phishing attack but could still fall into supply chain because it stems from a 3rd parrty vendor. Just depends on how you look at it. But not necesarily text book of supply chain. the relayadmin account needs its creds renewd and revoke sessions. the attacker may still have the creds and can get back in. We also need to scan for any kind of persistence from any indicators we can pull from the eng ws and hist and scan the network for them"

*Note on order 5: El confirmed afterward that "jumplists" was a slip for **runlists**. An NTFS runlist (data runs in the file's MFT record) lists the clusters that held the file, so a deleted file can be rebuilt by hand if the MFT record and clusters haven't been overwritten. Use "runlists" in the report. The recovery that worked in the exercise was carving from HIST02's disk; runlist recovery was proposed but not played out.*

## Impact

- Protection weakened on three feeders at two substations, for about 1 hour 45 minutes at Substation 12 and up to about 2 hours 40 minutes at Substation 3. No fault, outage or injury was reported.
- Relay settings for 18 substations and the grid network diagram were stolen.
- Line work delayed by at least 1 hour 45 minutes.

## Indicators

| Type | Indicator |
|---|---|
| IP address | 198.51.100[.]77, port 443, rented cloud server |
| Service | RelayAssist |
| File | `C:\ProgramData\RelayAssist\rasvc.exe` |
| SHA-256 (made up for the exercise) | `b3a86d1f4a21454e6a8ed4b39976648b434bcd3a340a8f36c808a5f0567122cb` |
| Behavior | Outbound connection every 60 seconds |
| Accounts | ctr-hale, relayadmin (used outside approved changes) |

## Never established

- How ctr-hale reached ENG-WS07, and whether MFA was in place
- How the attacker got the relayadmin password, and how they moved from ENG-WS07 to HIST02
- What happened on ENG-WS07 between January 8 and 12
- Whether relayadmin was changed on all 60 relays, and when
- When the crew was cleared to start
- Results of the final persistence search, and closure
- Who the attacker was and what they intended

## Suggested ATT&CK (check against the current version)

Enterprise: T1566 Phishing, T1199 Trusted Relationship, T1078 Valid Accounts, T1543.003 Windows Service, T1219 remote access tools, T1041 Exfiltration Over C2 Channel. ICS: T0836 Modify Parameter, T0837 Loss of Protection.
