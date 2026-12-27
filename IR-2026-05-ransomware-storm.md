# IR-2026-05: Ransomware during a storm outage

> **Training exercise, fictional data.** Ridgeline Electric & Fiber, its systems, accounts and people are invented. Addresses use reserved documentation ranges. The exercise gave weekdays and times but no calendar dates or time zone: the dates below were assigned for this report, and all times are local.

| | |
|---|---|
| **Organization** | Ridgeline Electric & Fiber (fictional electric and fiber utility) |
| **Incident window** | Wednesday 16 December 2026, 9:15 PM, to Thursday 17 December, 12:19 AM, dates assigned |
| **Detected** | About 11:40 to 11:50 PM: new services, cleared Security logs and deleted shadow copies on three servers |
| **Severity** | Critical: ransomware encrypting a file server while a storm had 2,300 customers out and crews on live lines |
| **Status at end of exercise** | Partly contained. Encryption on the HR server not yet confirmed stopped; recovery not started |
| **My role** | Technical lead: investigation, scope, evidence, analyst tasks and containment recommendations. A separate incident controller owned approvals, leadership updates and outside notifications |

## 1. Summary

During a storm that had 2,300 customers without power, an IT administrator's PC began talking to an outside address at 9:15 PM. Between about 11:40 and 11:50 PM, using the administrator's account from that PC, the intruder created a randomly named service on three servers, wiped their Security logs and deleted their shadow copies: the standard run-up to ransomware. By 11:58 PM, log clearing was found on five servers, each with a logon from the administrator's account.

At 12:03 AM, files on the HR file server started being renamed as encryption began. The administrator's account was suspended and the PC isolated at 12:05 AM, but encryption on the HR server continued, because it was running from the malicious service on the server itself. The same service was then found on the print, outage management and payroll servers.

The outage management server tracks storm crews for the control room. Rather than cut it off mid-storm, we agreed a plan with the control room: crews moved to radio and paper tracking, and the server got a controlled 30-minute isolation window with five minutes' warning.

About 40% of the HR server's files were encrypted by 12:16 AM. A tested offline backup from Tuesday 9:00 PM was available. No effect on crews or the outage response was reported.

## 2. Scope

| System | Role | How it was involved | State at end of exercise |
|---|---|---|---|
| IT admin's PC (10.20.8.31) | Admin workstation | Source of the attack; talking to 203.0.113[.]60 from 9:15 PM | Isolated 12:05 AM, left powered on |
| HR file server | File share | Malicious service; log cleared; encrypting from about 12:03 AM, about 40% lost by 12:16 AM | Isolated; memory capture finished |
| Print server | Printing | Malicious service; log cleared | Isolated |
| Outage management server | Tracks outages and crews for the control room | Malicious service; log cleared | Connected, pending a controlled isolation window |
| Payroll server | Payroll | Malicious service; log cleared | Access restricted |
| Backup scheduling server | Schedules backups | Log cleared; no malicious service found | Locked down and offline |
| IT administrator's account | Privileged account | Used to log on to all five servers from the PC | Suspended 12:03 AM |

**Data:** about 40% of HR files encrypted. Whether any data was stolen before encryption was not established.

## 3. Timeline

| Date and time | Source | Event |
|---|---|---|
| Tue 15 Dec, 9:00 PM | Backup team | Last offline backup. Tested good. |
| Wed 16 Dec, 9:15 PM | Analyst | Admin PC begins talking to 203.0.113[.]60. |
| About 11:40 to 11:50 PM | Analyst | On three servers: a new randomly named service, the Security log wiped, shadow copies deleted. All from the admin PC. **Detection.** |
| 11:58 PM | Analyst | 1102 (log cleared) found on five servers. 4624 shows the admin account on all five from that PC. Process creation (4688) was wiped with the logs. Service-install auditing (4697) was never enabled. |
| Thu 17 Dec, 12:01 AM | Backup team | Restoring the outage server would take about three hours. |
| 12:03 AM | Server team | Admin's account suspended. Memory capture running on three servers. HR files start changing names. |
| 12:04 AM | Control room | Asks for warning before the outage server is touched. |
| 12:05 AM | Network team | Admin PC isolated. Its connections to all five servers and the outside address end. |
| 12:07 AM | Server team | HR still encrypting, from the service on the server itself. Same kind of service found on the print and outage servers. |
| 12:12 AM | Controller | Approves containment. |
| 12:16 AM | Server team | HR and print isolated. Payroll has the service too. Backup scheduler clean. HR memory capture finished. About 40% of HR files encrypted. |
| 12:18 AM | Control room | Crew tracking moved to radio and paper. Outage server can be down 30 minutes with five minutes' warning. |
| 12:19 AM | Analyst | Asks where else to look for the new services. |

## 4. Technical findings

| # | Finding | Evidence | Confidence |
|---|---|---|---|
| F1 | The admin PC was the source of the attack and was talking to an outside address for about 2.5 hours before the servers were hit. | Network connections from 9:15 PM; all server logons from that PC | High |
| F2 | The intruder used the administrator's account to reach five servers. | 4624 logons on all five servers from the PC | High |
| F3 | The intruder prepared for ransomware by clearing Security logs and deleting shadow copies. | 1102 on five servers; shadow copy deletion on three | High |
| F4 | The ransomware ran as a randomly named service on each server, so isolating the source PC didn't stop encryption already running on the HR server. | HR still encrypting at 12:07 AM, after the PC was isolated | High |
| F5 | Four servers had the malicious service; the backup scheduler had its log cleared but no service, suggesting the intruder reached it but hadn't deployed there. | Server team checks, 12:07 and 12:16 AM | Medium |
| F6 | Logging gaps limited the investigation: 4688 was wiped and 4697 was never enabled, so the service installs had to be found another way (System log event 7045). | Analyst, 11:58 PM | High |
| F7 | A tested offline backup from Tuesday 9:00 PM was available, so roughly a day of changes was at risk on restore. | Backup team | High |

**Not established during the exercise:**

- How the admin PC was compromised, and what happened between 9:15 and 11:40 PM
- The ransomware family, service names, file paths, hashes and any ransom note
- Whether data was stolen before encryption
- Whether stopping the service ended the encryption on the HR server
- Results of the outage server work and the network-wide search
- Recovery steps and closure

## 5. Root cause and entry point

**Entry point:** the IT administrator's PC, which began talking to an outside address at 9:15 PM. How it was first compromised was not established.

**Contributing causes:**
- An administrator account was used from a daily workstation, so compromising one PC gave access to all five servers.
- Service-install auditing (4697) was off, and the Security logs could be cleared, which hid the intruder's steps.
- Nothing alerted on the PC's new outside connection for more than two hours.

## 6. Containment, eradication and recovery

### Decision log

My orders as technical lead, in order. Wording is cleaned up; what was ordered is unchanged.

| # | Order | Why | Outcome |
|---|---|---|---|
| 1 | "Shadow copies being deleted leads up to ransomware. We need to act quickly and accurately. Preserve the evidence from the three servers and the workstation. Suspend or temporarily disable the admin's access while preserving the evidence. Hunt all remaining servers for matching indicators. Verify our backups: can we recover, and from when? The analyst should look up 4697 for new service installs, 1102 for logs cleared, 4688 for process creation and 4624 for successful logons. Do we have associated IP addresses?" | Shadow-copy deletion meant encryption was minutes away. Cut the intruder's account, keep the evidence, and find out how far back we can recover. | Account suspended and memory captures started (12:03 AM); backup confirmed from Tuesday 9:00 PM; 1102 and 4624 results in by 11:58 PM. |
| 2 | (12:05 AM) "Wait, has the workstation been isolated? If not, isolate it immediately." | The source PC was still connected to all five servers and the outside address. | PC isolated, all its connections ended (12:05 AM). |
| 3 | Isolate HR, and don't shut it down unless isolation fails. Keep the admin PC isolated and powered on. Isolate print. Restrict payroll pending investigation. Lock down the backup scheduler. Leave the outage server connected until the control room and OT security agree on another way to track crews and a safe containment plan. I asked the controller to approve each. (Summarized.) | Contain each server according to what it does: a powered-on isolated server keeps memory evidence, and the outage server was keeping crews on live lines safe. | Controller approved (12:12 AM); HR and print isolated (12:16 AM); control room moved crews to radio and paper (12:18 AM). |
| 4 | "Preserve the completed memory capture and evidence. The server team needs to stop the malicious service or process. If encryption can't be stopped, power the server down as a last resort and accept the evidence loss. For the outage server, the control room gets its five minutes' warning and confirms they're tracking with pen and paper, and the 30-minute window is used for controlled isolation. While preserving evidence, track down and disable the suspicious service, then verify the server is no longer doing anything malicious. It has to be validated before reconnecting. The analyst should look up 7045 for service installs and 4688 as well, then look through telemetry for service configs. Then search the entire network for every malicious indicator we've found: executable paths, service names, timestamps, the admin account. The backup scheduler stays offline and protected until the whole incident is confirmed over." | Stop the encryption while keeping evidence where possible; switch to 7045 because 4697 was never enabled; protect the backups as the recovery path. | Open at the end of the exercise. |

### Actions taken

| Action | Who | When |
|---|---|---|
| Admin account suspended; memory capture started on three servers | Server team | 12:03 AM |
| Admin PC isolated, left powered on | Network team | 12:05 AM |
| Containment approved | Controller | 12:12 AM |
| HR and print servers isolated; payroll restricted; backup scheduler locked down | Server team | By 12:16 AM |
| Crew tracking moved to radio and paper | Control room | 12:18 AM |

### Recovery plan

- Restore the HR share from the Tuesday 9:00 PM offline backup once the service is removed and the server is validated clean.
- Keep the backup scheduler offline until closure so the backups can't be reached.
- Outage server: if it can't be cleaned in the 30-minute window, restoring it takes about three hours, so schedule that with the control room after the storm.

### Still required before closure

1. **Entry:** find how the admin PC was compromised and what happened between 9:15 and 11:40 PM.
2. **Accounts:** reset the administrator account and every privileged account used on the five servers; check for any accounts the intruder created.
3. **Systems:** search every server and workstation for the service, paths and timestamps; clean or rebuild the four infected servers and validate each before reconnecting.
4. **Data:** check for data theft before encryption (outbound volume from the PC and servers); identify the ransomware family.
5. **Watch:** monitor for 203.0.113[.]60, the service pattern and the admin account for at least 30 days.

## 7. Indicators of compromise

| Type | Indicator | Context |
|---|---|---|
| IP address | 203.0.113[.]60 | Outside address the admin PC talked to from 9:15 PM |
| Host | 10.20.8.31 | IT admin's PC, source of the attack |
| Service | New service with a random name | Installed on HR, print, outage and payroll servers; exact names not recorded |
| Event | 1102 on five servers | Security log cleared |
| Event | 4624 from 10.20.8.31 with the admin account on five servers | Lateral movement |
| Behavior | Shadow copy deletion | Ransomware preparation |

## 8. MITRE ATT&CK mapping

| Tactic | Technique | Evidence |
|---|---|---|
| Initial Access, Lateral Movement | T1078.002 Valid Accounts: Domain Accounts | Administrator account used on five servers |
| Persistence | T1543.003 Create or Modify System Process: Windows Service | Randomly named service on four servers |
| Execution | T1569.002 System Services: Service Execution | Ransomware run through the service |
| Defense Evasion | T1070.001 Indicator Removal: Clear Windows Event Logs | 1102 on five servers |
| Impact | T1490 Inhibit System Recovery | Shadow copies deleted |
| Impact | T1486 Data Encrypted for Impact | HR files encrypted |
| Command and Control | T1071 Application Layer Protocol (*candidate*) | Admin PC talking to 203.0.113[.]60; protocol not established |

## 9. What I'd do differently

Looking back at my own calls as technical lead:

1. **Isolate the source first.** My first order suspended the account and preserved evidence, but didn't isolate the admin PC; I had to come back at 12:05 AM to ask whether it had been done. My mistake was assuming it would have already been done because it was obvious to me. Lesson learned. By then encryption had already started. The PC connected to five servers and an outside address should be the first thing cut off.
2. **Use the outside address.** I asked whether we had associated IP addresses, then didn't act on the answer. I'd block 203.0.113[.]60 at the border and search every system's connections for it, since any other host talking to it is a second foothold.
3. **Ask how they got in.** My orders covered containment and recovery but not the entry point. The 2.5 hours between 9:15 and 11:40 PM is where the intruder got the admin account, and without it we can't be sure the way in is closed.
4. **Know the logging before asking for it.** I sent the analyst to 4697 first, which was never enabled, and switched to 7045 later. Knowing which events are actually collected would have saved time when it mattered.

## 10. Lessons learned and recommendations

| # | What happened | Recommendation | Owner |
|---|---|---|---|
| 1 | One administrator account on one daily-use PC reached every server. | Separate admin accounts from daily accounts, and allow server admin logons only from hardened admin workstations. | IT |
| 2 | 4697 was off, 4688 was in the same Security log the intruder wiped, and log clearing raised no alert. | Enable service-install and process-creation auditing, forward logs to the SIEM in real time so wiping the local copy loses nothing, and alert on 1102 and 7045 from unexpected sources. | Security |
| 3 | The admin PC talked to an outside address for 2.5 hours unnoticed. | Alert on new outside connections from admin workstations. | Security |
| 4 | The tested offline backup was the recovery path. | Keep offline, tested backups and keep the backup system out of reach of everyday admin accounts. | Backup team |
| 5 | Containing the outage server needed the control room's agreement mid-storm. | Pre-agree an OT containment plan for each control-room system, including manual fallbacks like radio and paper crew tracking. | Security, control room and OT security |
