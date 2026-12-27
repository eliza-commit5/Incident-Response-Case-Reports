# IR-2026-02: Fiber router mirroring customer traffic to an outside address

> **Training exercise, fictional data.** Ridgeline Electric & Fiber, its systems, accounts and people are invented. The exercise gave weekdays and times but no calendar dates or time zone: the dates below were assigned for this report, and all times are local.

| | |
|---|---|
| **Organization** | Ridgeline Electric & Fiber (fictional electric and fiber utility) |
| **Incident window** | Wednesday 2 December 2026 (phishing) to Tuesday 8 December 2026 (response), dates assigned |
| **Detected** | Tuesday 8 December, 2:15 AM, by the network team |
| **Severity** | High: customer traffic copied to an outside party; critical customer (hospital) on the affected router |
| **Status at end of exercise** | Contained, not closed. Eradication and closure criteria not yet met |
| **My role** | Technical lead: investigation, scope, evidence, analyst tasks and containment recommendations. A separate incident controller owned approvals, leadership updates and outside notifications |

## 1. Summary

An intruder changed the running configuration of a fiber aggregation router that serves about 6,000 customers and a hospital, so that it sent a copy of customer traffic to an outside address. The change was made with the network automation account from an old test server that was missing from the asset inventory, had no endpoint agent and sent no logs, yet could reach the management side of all 40 fiber routers. Before making the change, the intruder turned off the router's log forwarding.

The test server was cut off at the switch at 2:24 AM and the outside address was blocked at the border at 2:31 AM, which stopped the traffic copy. No customer lost service.

The investigation then showed the incident was wider than one router. Memory from the test server held a second account, belonging to a network engineer who had entered their password into a fake "VPN expiring" page six days earlier, and saved connections to three more routers. Two of those routers had an unknown admin account, `netmon2`. The third had sent 4 GB to a different outside address the previous Friday night.

**Confirmed touched:** 4 routers and 1 server. **Data exposed:** customer traffic for an unknown period, plus 4 GB of unknown content. **Still open:** how the intruder got from the engineer's account to the test server, what left the network, who else received the phishing email, and final eradication.

## 2. Scope

| Asset or account | Role | How it was involved | Confidence |
|---|---|---|---|
| Affected aggregation router | Carries ~6,000 customers and a hospital | Running config changed by the automation account; customer traffic mirrored outside; log forwarding turned off | Confirmed |
| Old test server | Unmanaged, in the router management network | Source of the router changes; held the engineer's account and saved connections to three other routers | Confirmed |
| Router A and Router B | Fiber routers | Unknown admin account `netmon2` added | Confirmed (config comparison) |
| Router C | Fiber router | Sent 4 GB to an outside address the previous Friday night; config now looks normal | Confirmed transfer; content unknown |
| Other 36 fiber routers | Fiber routers | Running config matched last week's saved copy | Not affected as far as config comparison shows |
| Network automation account | Runs jobs on all 40 routers | Used to make the changes | Confirmed compromised |
| Network engineer's account | Engineer's own account | Password entered on a phishing page; account found in the test server's memory | Confirmed compromised |
| `netmon2` | Unknown local admin on two routers | Created by the intruder | Confirmed malicious |

**Data:** copies of customer traffic, including traffic of a hospital, sent to an outside party. How much, for how long and whether it was encrypted in transit was not established. The 4 GB from Router C is unidentified.

## 3. Timeline

| Date and time | Source | Event |
|---|---|---|
| Wed 2 Dec | Network engineer (reported Tue 8 Dec, 2:20 PM) | Engineer receives an email saying their VPN is expiring, signs in on the linked page and gets an error. |
| Thu 3 Dec | Test server memory (found Tue 11:30 AM) | Saved connections from the test server to three other routers. |
| Thu 3 Dec | Router config comparison (Tue 2:10 PM) | Admin account `netmon2` added on two of those routers. |
| Fri 4 Dec, night | Analyst (confirmed Tue 2:15 PM) | Router C sends 4 GB to an outside address. |
| Tue 8 Dec, 2:02 AM | Network team | Log forwarding turned off on the affected router. |
| 2:15 AM | Network team | Running config changed by the automation account from an unrecognized server; customer traffic being copied to an outside address. Session still active. Change not saved to startup config. **Detection.** |
| 2:18 AM | Network team | Source server identified: in the router management network, not in inventory, looks like an old test server, reaches all 40 routers. |
| 2:19 AM | Analyst | Server has no endpoint agent and sends no logs to the SIEM. |
| 2:24 AM | Network team | Server cut off at the switch, left powered on. Its session to the router drops. |
| 2:25 AM | Network team | Impact check: disabling the automation account would stop jobs on all 40 routers; a reboot would drop 6,000 customers and the hospital for about 8 minutes. |
| 2:26 AM | Analyst | Router still sending customer traffic out. |
| 2:31 AM | Network team | Outside address blocked at the border. Traffic copy stops. **Containment.** |
| 9:00 AM | Controller | Reports traffic stopped, automation password changed, server offline. Leadership asks to announce the incident is over. Declined (see decision log). |
| 11:30 AM | Analyst | Test server memory shows the engineer's account and saved connections to three routers. |
| 11:32 AM | Network team | First look at those three routers: they appear normal. |
| 2:10 PM | Network team | All 39 other routers compared with last week's saved configs: 37 match, two have `netmon2`. |
| 2:15 PM | Analyst | 4 GB transfer from Router C confirmed. |
| 2:20 PM | Network engineer | Never logged in to the test server. Describes the phishing page. |

## 4. Technical findings

| # | Finding | Evidence | Confidence |
|---|---|---|---|
| F1 | The affected router's running config was changed to mirror customer traffic to an outside address, through a tunnel. | Network team review of the running config at 2:15 AM | High |
| F2 | The intruder disabled the router's log forwarding 13 minutes before the mirror change, so the SIEM had no router logs for the change itself. | Network team, 2:02 AM | High |
| F3 | The change was made with the network automation account from the unmanaged test server. | Router session source and account | High |
| F4 | The change was never saved to the startup config. It existed only in running memory, so a reboot would have erased it along with the router's local log and session table. | Network team, 2:15 and 2:24 AM | High |
| F5 | The test server was a blind spot: not in inventory, no agent, no SIEM logs, but with management reach to every fiber router. | Network team and analyst, 2:18–2:19 AM | High |
| F6 | The network engineer's credentials were stolen through a phishing page posing as a VPN-expiry notice. | Engineer's account; account found in test server memory; engineer never used the test server | High |
| F7 | The intruder reached three other routers from the test server, created `netmon2` on two and moved 4 GB off the third. | Test server memory, config comparison, transfer records | High for the access and the account; content of the 4 GB unknown |
| F8 | The intruder had access for at least five days (Thu 3 Dec to Tue 8 Dec) before detection. | Earliest confirmed activity on Thu 3 Dec | Medium: earlier activity is possible but not established |

## 5. Root cause and entry point

**Most likely entry point:** credential phishing. A network engineer entered their password on a fake VPN-expiry page on Wednesday 2 December, and that account later appears in the memory of the test server the intruder worked from.

**Contributing causes:**
- An old test server sat in the router management network, outside the inventory, with no agent and no logging, so the intruder could work from it without being seen.
- The automation account could change any of the 40 routers, and its use from an unexpected source raised no alert.
- Turning off a router's log forwarding raised no alert.

**Not established:** how the intruder got from the engineer's account to the test server, and how they obtained the automation account. Whether MFA was in place on the engineer's VPN account is also unknown.

## 6. Containment, eradication and recovery

### Decision log

My orders and questions as technical lead, in order. Wording is cleaned up; what was ordered and when is unchanged.

| # | Order or question | Why | Outcome |
|---|---|---|---|
| 1 | "What do we know about the server? Where on the network is it?" | Before acting on the router, find out what the attacker's source is and what else it can reach. | Server located in the management network with reach to all 40 routers (2:18 AM). |
| 2 | "Isolate it. Before we reboot the router, are there any logins or logs we need to get from it that we'd lose if we reboot? That account needs to be disabled as soon as possible. If we lose the change in a reboot, it needs to be documented before rebooting." | Cut off the attacker's foothold without destroying evidence; capture the volatile router state first. | Server cut off at the switch and left powered on (2:24 AM). The team flagged the 40-router impact of disabling the automation account. **No reboot was ordered.** |
| 3 | "Block the port the traffic is going out on and see if that stops it. The password for that account needs to at least be changed, or they'll just get right back in." | Stop the data leaving while keeping automation running. | The copy travelled in a tunnel with no port number, and the physical port was the customer uplink, so the network team blocked the destination address instead. Traffic stopped at 2:31 AM. Automation password changed. |
| 4 | On announcing the incident was over: "Not yet. We need time to run forensics and make sure no other systems are compromised." | One router and one server did not account for an intruder who had reach to all 40 routers. | Investigation continued; this found three more routers. |
| 5 | "Check the other 39 routers to make sure no changes were made on them. The password on that second account needs to be changed. I need all history on the other connections. Did any data get moved out of our network with them?" | Scope everything the attacker could reach, not only what alerted. | 37 routers clean, 2 with `netmon2`; 4 GB transfer from Router C confirmed. |
| 6 | "Disable that account and find the email to see if anyone else got it. For this to be over we need the source of origin, confirmation that all malicious accounts are disabled, and confirmation that no other user accounts are compromised." | Close the entry point and define closure. | Open at the end of the exercise. |

### Actions taken

| Action | Who | When |
|---|---|---|
| Test server cut off at the switch, left powered on | Network team | 2:24 AM |
| Outside address blocked at the border | Network team | 2:31 AM |
| Automation account password changed | Network team | By 9:00 AM |
| Other 39 routers compared with saved configs | Network team | 2:10 PM |
| Network engineer's account: password change, then disable | Ordered by me; completion not recorded | Afternoon |

### Still required before closure

Closure was defined during the exercise as accounts only. It needs five parts:

1. **Entry:** confirm the phishing path and how the intruder reached the test server; find every recipient of the phishing email and check who else entered credentials.
2. **Accounts:** disable `netmon2` on both routers; confirm the engineer's and automation accounts are secured; review all router local accounts, not only the automation account.
3. **Systems:** capture the affected router's running config, session table and local log, then restore it to a known-good config; preserve and image the test server, then decommission it; restore Router A, B and C from known-good configs.
4. **Data:** determine how long mirroring ran and what Router C sent; hand the exposure of customer and hospital traffic to the controller for legal and regulatory review.
5. **Watch:** a defined monitoring period (for example 30 days) for the automation account, any new router account, logging changes and the outside addresses.

## 7. Indicators of compromise

| Type | Indicator | Context |
|---|---|---|
| Account | `netmon2` | Unauthorized local admin on two fiber routers |
| Host | Unmanaged test server in the router management network | Attacker's working host; not in inventory |
| Config | Traffic mirror session to an outside destination | Added to the affected router's running config, not saved |
| Config | Log forwarding removed | Affected router, 2:02 AM |
| Behavior | Automation account used from an unknown source | Normal source is the automation server only |
| Email | "VPN expiring" message with a sign-in link | Phishing lure sent to the network engineer |
| Network | Two outside addresses | **Not recorded during the exercise.** The mirror destination and Router C's destination were never written down |

## 8. MITRE ATT&CK mapping

Mapped from the evidence in this report. Techniques marked *candidate* fit the evidence but the exact method wasn't established.

| Tactic | Technique | Evidence |
|---|---|---|
| Initial Access | T1566.002 Phishing: Spearphishing Link | Fake VPN-expiry page |
| Initial Access, Persistence | T1078 Valid Accounts | Engineer's account and the automation account |
| Persistence | T1136 Create Account | `netmon2` on two routers |
| Lateral Movement | T1021 Remote Services (*candidate*, protocol unknown) | Saved connections from the test server to three routers |
| Defense Evasion | T1562.006 Impair Defenses: Indicator Blocking | Log forwarding turned off (check this sub-technique against the current ATT&CK release before publishing) |
| Exfiltration | T1020.001 Automated Exfiltration: Traffic Duplication | Mirror session sending customer traffic outside |
| Exfiltration | T1048 Exfiltration Over Alternative Protocol (*candidate*) | 4 GB from Router C; channel not established |

## 9. What I'd do differently
 
Looking back at my own calls as technical lead:
 
1. **Block the destination, not a port.** I ordered the outgoing port blocked before confirming how the copy was leaving. Once it was clear the traffic travelled in a tunnel with no port, and the physical port was the customer uplink, the right first move was the one the network team made: block the outside address at the border. Next time I'd ask how the data is leaving before choosing what to block.
2. **Ask what breaks before cutting something off.** I asked for the automation account to be disabled as soon as possible, before knowing it ran jobs on all 40 routers. Changing its password and restricting where it can be used from would have locked the intruder out without stopping automation. Before disabling an account or isolating a system, I now ask what depends on it.
3. **Scope the whole reachable group in the first hour.** The test server could reach all 40 routers, but the comparison of the other 39 only happened that afternoon. I'd order it as soon as I learned the server's reach, and treat every router it could touch as suspect until checked.
4. **Treat every account on the attacker's host as stolen.** The engineer's account sat in the test server's memory. I'd assume any credential used or stored on a compromised host is compromised, and reset them all at once instead of one at a time as they turn up.
5. **Flag data exposure to the controller right away.** Customer traffic, including a hospital's, was being copied to an outside party. I'd tell the controller as soon as that was confirmed so legal and regulatory review could start that night, rather than leaving it until scoping was done.
6. **Define closure in full from the start.** My first closure criteria covered accounts only. I now close against five checks: Entry, Accounts, Systems, Data and Watch.

## 10. Lessons learned and recommendations

| # | What happened | Recommendation | Owner |
|---|---|---|---|
| 1 | A server nobody knew about could manage every fiber router and was invisible to monitoring. | Reconcile the router management network against inventory; anything that can reach it gets an agent and SIEM logging, or is removed. | Network team, with security |
| 2 | The other 39 routers weren't checked until the afternoon. | When an attacker's host can reach a group of devices, scope the whole group in the first hour. Keep daily config backups so comparison is quick. | Security (technical lead) |
| 3 | Copied customer traffic, including a hospital's, wasn't flagged to the controller for legal review during the night. | Any confirmed exposure of customer data goes to the controller as soon as it's known, for legal and regulatory assessment. | Technical lead to controller |
| 4 | The first closure list covered accounts only. | Use a five-part closure checklist: Entry, Accounts, Systems, Data, Watch. | Security |
| 5 | Router log forwarding was turned off with no alert. | Alert on loss of logs from any network device, and on logging config changes. | Security (SIEM) |
| 6 | The automation account was used from an unknown source with no alert. | Restrict the automation account to its known source addresses on every router, and alert on any other source. | Network team |
| 7 | Volatile evidence lived only in the router's running memory. | Add a network-device evidence step to the IR playbook: capture running config, sessions and local logs before any reload. | Security |
| 8 | A credential phishing page succeeded against a network engineer. | Phishing-resistant MFA for VPN and network administration; report-phishing training for privileged staff. | IT and security |
