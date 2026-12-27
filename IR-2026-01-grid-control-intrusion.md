# IR-2026-01: Intruder operating a grid control screen

> **Training exercise, fictional data.** Ridgeline Electric & Fiber, its systems, accounts and people are invented. The exercise gave a weekday and times but no calendar date or time zone: the date below was assigned for this report, and all times are local.

| | |
|---|---|
| **Organization** | Ridgeline Electric & Fiber (fictional electric and fiber utility) |
| **Incident window** | Saturday 21 November 2026, 9:40 to about 9:53 PM, date assigned |
| **Detected** | 9:40 PM, when a control room operator saw the mouse on the control screen move by itself |
| **Severity** | Critical: unauthorized operation of a substation breaker; about 900 customers lost power |
| **Status at end of exercise** | Unresolved. The intruder was back on the jump server with a different account |
| **My role** | Technical lead: investigation, scope, evidence, analyst tasks and containment recommendations. A separate incident controller owned approvals, leadership updates and outside notifications. One analyst was on shift |

## 1. Summary

On a Saturday night, the mouse on a control room operator's grid control screen started moving by itself. The intruder had come in over the VPN, then to the grid jump server, then to the operator's control machine by Remote Desktop, using the account of an engineer who was on vacation.

The control machine was the operator's view and control of three substations, and the backup console was down for maintenance until Monday, so isolating it would have left those substations unmonitored. While we worked through that, the intruder opened the breaker control window for Substation 7. The engineer's account was disabled at 9:44 PM, but the open Remote Desktop session stayed connected, and a minute later the intruder opened the Substation 7 breaker. About 900 customers lost power.

Blocking Remote Desktop (port 3389) from the jump server to the grid network and clearing the session by hand gave the operator the screen back at 9:46 PM. But the intruder was still on the VPN and the jump server, and tried a second control machine over VNC. Blocking their IP address dropped the VPN session; about four minutes later they were back from a new address with a different account. The exercise ended there, unresolved.

## 2. Scope

| Asset or account | How it was involved | Confidence |
|---|---|---|
| Operator's control machine | Taken over by Remote Desktop; used to open the Substation 7 breaker | Confirmed |
| Grid jump server | The intruder's path into the grid network; still under their control at the end | Confirmed |
| VPN | Entry point, used twice from two addresses | Confirmed |
| Vacationing engineer's account | Used on the VPN, jump server and control machine | Confirmed stolen |
| Second account | Used when the intruder came back | Confirmed stolen; owner unknown |
| Second control machine | Targeted over VNC (port 5900) | Attempted; whether reached is unknown |
| Substation 7 breaker | Opened without authorization | Confirmed |

**Impact:** about 900 customers without power; one unauthorized breaker operation. When power was restored was not recorded.

## 3. Timeline

| Time | Source | Event |
|---|---|---|
| 9:40 PM | Control room operator | Mouse on the control screen moves by itself. No breakers moved. Operator can still use the screen. **Detection.** |
| 9:43 PM | Operator | Isolating the machine would remove view and control of three substations. The backup console is down for maintenance until Monday. The intruder opens the breaker control window for Substation 7. |
| 9:43 PM | Analyst | The live Remote Desktop session comes from the grid jump server, under the account of an engineer who is on vacation. The jump server was reached over the VPN. |
| 9:44 PM | Analyst | Engineer's account disabled. The Remote Desktop session is still connected. |
| 9:44 PM | Operator | Breaker opened at Substation 7. About 900 customers lose power. |
| 9:46 PM | Firewall admin | Port 3389 blocked from the jump server to the grid network. The open session had to be cleared by hand. |
| 9:46 PM | Operator | Mouse stops. Operator has the screen back. |
| 9:47 PM | Analyst | The intruder's VPN session is still up and they're still on the jump server. They try a second control machine over VNC, port 5900. |
| 9:49 PM | Analyst | Blocking the intruder's IP address drops the VPN session. |
| About 9:53 PM | Analyst | The intruder is back from a new IP address with a different account. (Time corrected: the exercise reported the return as "four minutes later" in the 9:49 entry.) |

## 4. Technical findings

| # | Finding | Evidence | Confidence |
|---|---|---|---|
| F1 | The intruder reached the control machine through VPN, then jump server, then Remote Desktop, using a stolen engineer account. | Session source and account, 9:43 PM | High |
| F2 | Disabling an account doesn't end a session that's already logged in. | Session still connected after the 9:44 PM disable; breaker opened the same minute | High |
| F3 | The jump server, the only approved route into the grid network, was itself under the intruder's control, so blocking one protocol from it left others open. | VNC attempt after the 3389 block | High |
| F4 | The intruder had more than one stolen account and could change source address, so blocking an address or one account only delayed them. | Return with a new address and account at about 9:53 PM | High |
| F5 | The breaker operation was a cyber action, not an equipment fault. | Operator watched it happen through the intruder's session | High |

**Not established during the exercise:**

- How the engineer's VPN account was stolen, and whether MFA was in place
- The second account's owner, and either outside IP address
- When power was restored
- Whether the intruder reached the second control machine
- Whether and how the intruder was finally removed

## 5. Root cause and entry point

**Entry point:** the VPN, using a stolen engineer account. How the account was stolen was not established.

**Contributing causes:**
- An account belonging to someone on vacation stayed active and could reach the grid network.
- One jump server carried every route into the grid network, and once it was compromised every protocol from it was usable.
- The backup console was out of service, so the one control machine couldn't be isolated without losing view of three substations.

## 6. Containment, eradication and recovery

### Decision log

My orders as technical lead, in order. Wording is cleaned up; what was ordered is unchanged.

| # | Order | Why | Outcome |
|---|---|---|---|
| 1 | "That machine needs to be isolated. I need all logs and memory to begin investigating what's remoted into it." | Stop the intruder's control and keep the evidence. | Not done: the operator explained isolation would remove view and control of three substations with no backup console. |
| 2 | "Disable the engineer's account immediately." | Cut off the stolen account. | Disabled at 9:44 PM, but the open session stayed connected and the breaker was opened. |
| 3 | "Close port 3389." | End the Remote Desktop session without isolating the control machine. | Blocked from the jump server at 9:46 PM; session cleared by hand; operator got the screen back. |
| 4 | "The system operator needs to make the decision on closing the breaker, not me. We need to block the IP, then begin hunting for the origin." | Grid operations belong to the operator; security's job is to remove the intruder. | IP blocked at 9:49 PM, dropping the VPN session; the intruder returned at about 9:53 PM with a new address and account. |

### Actions taken

| Action | Who | When |
|---|---|---|
| Engineer's account disabled | Analyst | 9:44 PM |
| Port 3389 blocked from the jump server to the grid network; session cleared by hand | Firewall admin | 9:46 PM |
| Intruder's IP address blocked; VPN session dropped | Analyst | 9:49 PM |
| Breaker restoration | Left to the system operator | Not recorded |

### Still required before closure

1. **Entry:** find how the engineer's account and the second account were stolen; check the VPN for MFA.
2. **Accounts:** treat every account used on the jump server as stolen and reset them; disable VPN access for anyone who doesn't need it tonight.
3. **Systems:** cut the jump server off from the grid network entirely (or take it offline and preserve it), then image it and both control machines; check whether the second control machine was reached.
4. **Data:** collect VPN, jump server and control machine logs for both sessions; record when power was restored.
5. **Watch:** monitor the VPN and grid network for both addresses and both accounts; hand outside notifications for a breaker operation by an intruder to the controller.

## 7. Indicators of compromise

| Type | Indicator | Context |
|---|---|---|
| Account | Vacationing engineer's account | Used on the VPN, jump server and control machine |
| Account | Second account | Used on the return; owner not established |
| Network | Two outside IP addresses | **Not recorded during the exercise** |
| Behavior | Remote Desktop from the jump server to a control machine outside the account owner's schedule | Lateral movement |
| Behavior | VNC (port 5900) from the jump server to a control machine | Second lateral movement attempt |

## 8. MITRE ATT&CK mapping

Enterprise and ICS techniques.

| Tactic | Technique | Evidence |
|---|---|---|
| Initial Access | T1133 External Remote Services | VPN |
| Initial Access, Persistence | T1078 Valid Accounts | Engineer's account and a second account |
| Lateral Movement | T1021.001 Remote Services: Remote Desktop Protocol | Jump server to control machine |
| Lateral Movement | T1021.005 Remote Services: VNC | Attempt on a second control machine |
| Execution (ICS) | T0823 Graphical User Interface | Breaker operated through the control screen |
| Impair Process Control (ICS) | T0831 Manipulation of Control | Unauthorized breaker opening |

## 9. What I'd do differently

Looking back at my own calls as technical lead:

1. **Ask what isolation costs before ordering it on a control system.** My first order was to isolate the control machine, before asking what it did. It was the operator's only view of three substations. On a control system, I'd ask first what we lose, then contain at the path the intruder is using, not at the machine the operator depends on.
2. **End the session, not only the account.** Disabling the engineer's account left the logged-in session running, and the breaker was opened in that gap. I'd ask for the session to be killed, or the path blocked, at the same time as the account is disabled.
3. **Cut the whole path, not one port and one address.** Blocking 3389 left VNC open, and blocking one address only lasted four minutes. Once the jump server was in the intruder's hands, I'd have it cut off from the grid network entirely, with the VPN closed for all but essential users, rather than blocking one protocol or address at a time.
4. **Treat every account on the jump server as stolen.** The intruder returned with a second account. Any account used on a compromised jump server should be reset together, before they can switch to it.
5. **Keeping the breaker decision with the operator was right.** I'd do that again: grid operations belong to the operator, and security's job is to get the intruder out.

## 10. Lessons learned and recommendations

| # | What happened | Recommendation | Owner |
|---|---|---|---|
| 1 | A vacationing engineer's account could reach the grid network. | Disable or restrict grid access for staff on leave; require phishing-resistant MFA on VPN and jump server access. | IT and OT security |
| 2 | The only backup console was down, so the control machine couldn't be isolated. | Don't let the backup console and the jump server's security controls both be single points of failure; schedule maintenance so a backup is always available. | Control room and OT |
| 3 | Once the jump server was compromised, every protocol from it was open. | Allow only the protocols and destinations each role needs from the jump server, and give security a pre-agreed way to cut it off from the grid network. | OT security |
| 4 | Disabling an account left its session live. | Add "end active sessions" to the account-containment step in the OT playbook. | Security |
| 5 | Containment on a control system needed the operator's input mid-incident. | Pre-agree, with operations, what security can isolate on its own and what needs the operator, for each control system. | Security and operations |
| 6 | A breaker was operated by an intruder. | Hand outside notifications for any cyber incident affecting grid operations to the controller at once. | Technical lead to controller |
