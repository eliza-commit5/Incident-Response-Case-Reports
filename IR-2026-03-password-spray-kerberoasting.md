# IR-2026-03: Password spray, Kerberoasting and payroll data theft

> **Training exercise, fictional data.** Ridgeline Electric & Fiber, its systems, accounts and people are invented. The exercise gave a weekday and times but no calendar date or time zone: the date below was assigned for this report, and all times are local.

| | |
|---|---|
| **Organization** | Ridgeline Electric & Fiber (fictional electric and fiber utility) |
| **Incident window** | Thursday 19 November 2026, about 10:16 to 10:55 AM, date assigned |
| **Detected** | 10:20 AM: one billing workstation failing to sign in to 300 accounts |
| **Severity** | High: payroll data copied and partly sent outside; four accounts stolen, 17 more exposed |
| **Status at end of exercise** | Contained. Forensic image of the workstation pending; entry point unknown |
| **My role** | Technical lead: investigation, scope, evidence, analyst tasks and containment recommendations. A separate incident controller owned approvals, leadership updates and outside notifications. The analyst on shift was in their second week |

## 1. Summary

A billing workstation tried to sign in to 300 accounts, one password each: a password spray. One guess worked, against a help desk account. Using it, the intruder requested Kerberos service tickets for 20 service accounts in two seconds, which is Kerberoasting: collecting tickets so the service account passwords can be cracked offline.

At least three service account passwords were then obtained, most likely by cracking the tickets. svc_files logged on to the finance file server for the first time ever and opened the payroll folder; svc_print and later svc_badge, which reaches the door badge server, were also used from the same workstation. The workstation's user was out sick and nobody was at it.

The help desk account was reset at 10:32 AM. svc_files was reset at 10:34 AM, but its open connection kept copying. The workstation was blocked from the finance server at 10:39 AM, after 2.1 GB of payroll files had been copied. By 10:52 AM it was uploading to an outside address, and about 350 MB had left when it was isolated and the address blocked at 10:55 AM. The workstation was left powered on for a forensic image.

## 2. Scope

| Asset or account | How it was involved | Confidence |
|---|---|---|
| Billing workstation | Source of the spray, Kerberoasting, file copying and upload. Its user was out sick | Confirmed |
| Help desk account | Password guessed in the spray; used to request 20 service tickets | Confirmed stolen |
| svc_files | Stolen, most likely cracked; logged on to the finance file server, copied payroll files. Also runs finance's nightly file transfers | Confirmed stolen |
| svc_print | Stolen, most likely cracked; validated from the workstation. Use unknown | Confirmed stolen |
| svc_badge | Stolen, most likely cracked; logged on to the door badge server | Confirmed stolen |
| 17 other service accounts | Tickets requested, so their passwords could be cracked offline. Some run billing and the outage reporting line | Exposed |
| Finance file server | Payroll folder opened and copied | Confirmed |
| Door badge server | Logged on to with svc_badge | Confirmed; actions unknown |

**Data:** 2.1 GB of payroll files copied from the finance server to the workstation; about 350 MB uploaded to an outside address. Which files left was not established.

## 3. Timeline

| Time | Source | Event |
|---|---|---|
| About 10:16 AM | File server, 4624 | svc_files logs on to the finance file server for the first time ever, from the billing workstation. |
| 10:20 AM | Opening report | The billing workstation failed to sign in to 300 accounts, one try each. A help desk account worked, then requested tickets for 20 service accounts. **Detection.** |
| 10:24 AM | Domain controller, 4776 | svc_print validated from the same workstation. |
| 10:26 AM | Analyst | 4769 shows 20 ticket requests from the help desk account in two seconds. 4625 shows almost nothing on the domain controller. |
| 10:27 AM | File server admin | svc_files is connected and opening the payroll folder. The account also runs finance's nightly file transfers. |
| 10:28 AM | Help desk manager | The help desk account's owner is present and hasn't used a billing computer. |
| 10:32 AM | Help desk manager | Help desk account reset and signed out everywhere. |
| 10:33 AM | Analyst | 4776 shows svc_files at 10:16 and svc_print at 10:24, both successful. |
| 10:34 AM | File server admin | svc_files reset, but its connection is still open. 1.2 GB of payroll files copied to the billing workstation. |
| 10:35 AM | Applications team | Some of the 20 service accounts run billing, the outage reporting line and door badges. |
| 10:39 AM | File server admin | Workstation blocked from the finance server. Copying stopped at 2.1 GB. Both service accounts reset. |
| 10:52 AM | Analyst | Workstation uploading to an outside address, about 300 MB so far. svc_badge logs on to the door badge server from it. |
| 10:53 AM | Billing supervisor | The workstation's user is out sick. Nobody is at it. |
| 10:55 AM | Network team | Workstation isolated and still powered on. Outside address blocked. About 350 MB left the network. |

## 4. Technical findings

| # | Finding | Evidence | Confidence |
|---|---|---|---|
| F1 | A password spray from the billing workstation found one valid password, for a help desk account. | 300 failures, one per account; help desk account succeeded | High |
| F2 | The help desk account was used to Kerberoast 20 service accounts. | 4769: 20 service ticket requests in two seconds | High |
| F3 | At least three of the Kerberoasted service accounts were then used from the workstation: svc_files, svc_print and svc_badge. Their passwords were most likely cracked from the tickets. | 4776 and 4624 successes from the workstation | High that they were used; cracking is the likely method |
| F4 | svc_files was used against the finance server for the first time ever, to copy payroll files. | First-ever 4624 on the file server; file server admin | High |
| F5 | Resetting a password didn't end an open file-share connection; blocking the workstation did. | svc_files kept copying after its 10:34 AM reset until the 10:39 AM block | High |
| F6 | The spray's failures didn't show as 4625 on the domain controller. Spray failures against Kerberos would normally appear as pre-authentication failures, event 4771. | 4625 search returned almost nothing | Medium: 4771 wasn't searched |
| F7 | Nobody was at the workstation, so the activity was remote or automated. | Billing supervisor, 10:53 AM | High |

**Not established during the exercise:**

- How the billing workstation was compromised, and by whom
- The outside address, and exactly which payroll files left
- What svc_print and svc_badge were used for
- Results of the forensic image

## 5. Root cause and entry point

**Entry point:** the billing workstation was under the intruder's control before 10:16 AM. How it was compromised was not established.

**Contributing causes:**
- A help desk account had a password weak enough to fall to a one-guess-per-account spray.
- Service accounts had passwords weak enough to crack offline, and Kerberos tickets could be requested for them with weak encryption.
- svc_files could open the payroll folder from a billing workstation, and its first-ever logon to the finance server raised no alert.

## 6. Containment, eradication and recovery

### Decision log

My orders and questions as technical lead, in order. Wording is cleaned up; what was ordered is unchanged.

| # | Order or question | Why | Outcome |
|---|---|---|---|
| 1 | Asked what the 20 ticket requests meant. | Understand the technique before choosing actions. | Identified as Kerberoasting: the service account passwords could be cracked offline. |
| 2 | Gave the analyst the event IDs to search: 4625, 4624, 4768, 4769, 4776, 4648, 4740. | A second-week analyst needed a map of where spray and Kerberos activity shows up. | 4769 confirmed the ticket requests; 4625 showed almost nothing. |
| 3 | "Reset the help desk user's account and revoke all sessions. Reset the password on all affected service accounts. Search for event 4776, the domain controller validating credentials for an account, and tell me everything that comes back." | Cut off the first stolen account; find which service accounts had actually been used. | Help desk account reset (10:32 AM); 4776 showed svc_files and svc_print (10:33 AM). |
| 4 | "Reset both service account passwords. Leave the rest unless we see they're compromised. Block the IP this data is flowing to." | Avoid breaking billing, the outage line and badges by resetting all 20 at once. | svc_files reset (10:34 AM); workstation blocked from the finance server (10:39 AM). |
| 5 | "Block that IP immediately. Isolate that workstation immediately." | Data was leaving the network. | Workstation isolated and outside address blocked (10:55 AM). |
| 6 | "Reset the svc_badge account. Begin resetting the rest of the 17 as a safety measure. No, don't shut it off. We need a forensic image first." | svc_badge was now in use; the other 17 were exposed; shutting the workstation down would lose its memory. | Workstation left powered on for imaging. |

### Actions taken

| Action | Who | When |
|---|---|---|
| Help desk account reset, signed out everywhere | Help desk manager | 10:32 AM |
| svc_files reset | File server admin | 10:34 AM |
| Workstation blocked from the finance server; svc_files and svc_print reset | File server admin | 10:39 AM |
| Workstation isolated, left powered on; outside address blocked | Network team | 10:55 AM |
| svc_badge reset; resets of the other 17 service accounts started | Ordered by me | After 10:55 AM |

### Still required before closure

1. **Entry:** image the workstation and find how it was compromised.
2. **Accounts:** finish resetting all 20 service accounts with long random passwords; check for any account the intruder created; review what the help desk account could do.
3. **Systems:** check what svc_print and svc_badge did, especially on the door badge server; rebuild the workstation after imaging.
4. **Data:** identify which payroll files left in the 350 MB, and hand the exposure of employee payroll data to the controller for legal review.
5. **Watch:** monitor all 20 service accounts and the outside address for 30 days.

## 7. Indicators of compromise

| Type | Indicator | Context |
|---|---|---|
| Host | Billing workstation | Source of all activity; user out sick |
| Behavior | 300 sign-in failures, one per account | Password spray |
| Event | 4769: 20 service ticket requests in two seconds from one account | Kerberoasting |
| Event | First-ever 4624 for svc_files on the finance file server | Use of a cracked service account |
| Accounts | Help desk account, svc_files, svc_print, svc_badge | Confirmed stolen |
| Network | Outside upload address | **Not recorded during the exercise** |

## 8. MITRE ATT&CK mapping

| Tactic | Technique | Evidence |
|---|---|---|
| Credential Access | T1110.003 Brute Force: Password Spraying | 300 accounts, one try each |
| Credential Access | T1558.003 Steal or Forge Kerberos Tickets: Kerberoasting | 20 service tickets in two seconds |
| Defense Evasion, Lateral Movement | T1078.002 Valid Accounts: Domain Accounts | Stolen service accounts used |
| Lateral Movement | T1021.002 Remote Services: SMB/Windows Admin Shares | svc_files on the finance file server |
| Collection | T1039 Data from Network Shared Drive | Payroll folder copied |
| Exfiltration | T1041 Exfiltration Over C2 Channel (*candidate*) | 350 MB uploaded; channel not established |

## 9. What I'd do differently

Looking back at my own calls as technical lead:

1. **Isolate the attacking workstation first.** We knew the billing workstation was the source by 10:26 AM, but it wasn't isolated until 10:55 AM, after I ordered it in response to the upload. Isolating it at 10:26 would have stopped the copying, the badge server logon and the 350 MB upload, while keeping it powered on for the image.
2. **Reset every Kerberoasted account, not only the ones seen in use.** Once the tickets were requested, the intruder could crack those passwords offline at any time. I initially left 17 accounts alone to avoid breaking billing and the outage line, and only started resetting them after svc_badge turned up. I'd coordinate the resets of all 20 with the applications team from the start.
3. **Ask for 4771.** My event list was missing 4771, the Kerberos pre-authentication failure, which is where a spray against Kerberos normally shows up. That's why the 300 failures were never located on the domain controller.
4. **Block the path, not only the password.** Resetting svc_files didn't end its open connection; blocking the workstation did. When an account is actively being used, I'd cut the connection as well as change the password.

## 10. Lessons learned and recommendations

| # | What happened | Recommendation | Owner |
|---|---|---|---|
| 1 | Service account passwords could be cracked offline. | Use group managed service accounts or 25+ character random passwords for service accounts; disable weak Kerberos encryption (RC4) where possible. | IT (identity) |
| 2 | A help desk password fell to a spray. | Ban common passwords, and add MFA for staff accounts. | IT (identity) |
| 3 | Nothing alerted on 20 ticket requests in two seconds, or on a service account's first logon to a server. | Alert on bursts of 4769 from one account, on 4771 spikes, and on service accounts logging on interactively or to new hosts. | Security |
| 4 | svc_files could read payroll interactively from any workstation. | Restrict service accounts to the hosts and shares their jobs need. | IT and finance |
| 5 | Employee payroll data left the network. | Hand data exposure to the controller for legal review as soon as it's confirmed. | Technical lead to controller |
