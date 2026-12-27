# IR-2026-04: CFO mailbox used for payment fraud through a rogue mail app

> **Training exercise, fictional data.** Ridgeline Electric & Fiber, its systems, accounts and people are invented. The exercise gave weekdays and times but no calendar dates or time zone: the dates below were assigned for this report, and all times are local.

| | |
|---|---|
| **Organization** | Ridgeline Electric & Fiber (fictional electric and fiber utility) |
| **Incident window** | Thursday 10 December 2026 (phishing) to Monday 14 December 2026 (response), dates assigned |
| **Detected** | Monday 14 December, 8:15 AM, when the CFO denied requesting a payment change |
| **Severity** | High: $62,000 lost to fraud; executive and payroll mailboxes readable by the intruder |
| **Status at end of exercise** | Contained, not closed. Recovery of the $62,000 and full scoping still open |
| **My role** | Technical lead: investigation, scope, evidence, analyst tasks and containment recommendations. A separate incident controller owned approvals, leadership updates and outside notifications |

## 1. Summary

The CFO entered their credentials on a phishing page on Thursday. The first response that day reset the password, ended the CFO's sessions and found no inbox rules. MFA was on. But two minutes after an unknown sign-in, an app called "Mail Backup Pro" had been approved on the CFO's account, with permission to read and send mail and a webhook running. That first response didn't check approved apps, so the intruder kept access to the mailbox.

On Friday, accounts payable paid $62,000 to a vendor's "new account", requested from the CFO's mailbox. That night, another email from the CFO's real account asked to change a second vendor's bank details. On Monday, a $480,000 payment to the new account was due at 10:00 AM when the CFO said they had never sent the request.

The $480,000 payment was canceled at 8:22 AM, and the CFO confirmed in person that neither request was theirs. The rogue app was found on the CFO's account at 8:40 AM. The phishing email had reached six other people: two clicked, and one of them, the payroll manager, had approved the same app.

**Confirmed compromised:** the CFO's and the payroll manager's mailboxes. **Financial impact:** $62,000 paid to a fraudulent account, recovery unknown; $480,000 stopped. **Still open:** how the sign-in got past MFA, what mail was read, whether payroll data was taken, and whether anyone else approved the app.

## 2. Scope

| Asset or account | How it was involved | Confidence |
|---|---|---|
| CFO's account and mailbox | Credentials phished; unknown sign-in; "Mail Backup Pro" approved with read and send permissions and a webhook; used to send two fraudulent payment requests | Confirmed |
| Payroll manager's account and mailbox | Clicked the phishing email; same app approved | Confirmed compromised |
| Second person who clicked | Clicked the phishing email | Unknown: checks ordered |
| Four other recipients | Received the phishing email, didn't click | Not compromised as far as known |
| CFO's laptop | Scanned | Clean so far |
| Accounts payable process | Accepted bank-detail changes by email | Process weakness exploited |

**Money:** $62,000 paid on Friday to an account controlled by the fraudster. A $480,000 payment to the same new account was canceled before release.

**Data:** the intruder could read both mailboxes. What they read, and whether payroll data was taken from the payroll manager's mailbox, was not established.

## 3. Timeline

| Date and time | Source | Event |
|---|---|---|
| Thu 10 Dec | CFO and analyst | CFO reports a phishing page. Password reset, sessions ended, no inbox rules found. MFA is on. |
| Thu 10 Dec | Sign-in and app records (found Mon 8:40 AM) | One unknown sign-in to the CFO's account. Two minutes later, "Mail Backup Pro" is approved on the account, with permission to read and send mail and a webhook running. |
| Fri 11 Dec, 4:50 PM | Accounts payable (disclosed Mon 8:22 AM) | $62,000 paid to a vendor's "new account", requested from the CFO's mailbox. |
| Fri 11 Dec, night | Accounts payable | Email from the CFO's real account asks to change another vendor's bank details. |
| Mon 14 Dec, 8:15 AM | Opening report | A $480,000 payment to the new account is due out at 10:00 AM. The CFO says they never sent the request. **Detection.** |
| 8:22 AM | Accounts payable | $480,000 payment canceled. The earlier $62,000 payment is disclosed. |
| 8:25 AM | CFO, in person | Confirms neither request was theirs. |
| 8:40 AM | Analyst | CFO's password reset again, sessions ended, no inbox rules. Laptop scan clean so far. Rogue app found. |
| 8:44 AM | Email team | Six other people received the phishing email. Two clicked. One, the payroll manager, has the same app approved. |

## 4. Technical findings

| # | Finding | Evidence | Confidence |
|---|---|---|---|
| F1 | The CFO's credentials were phished on Thursday. | CFO's report; unknown sign-in the same day | High |
| F2 | The intruder approved a mail app on the CFO's account two minutes after signing in, giving lasting read and send access to the mailbox. | Sign-in and app approval records | High |
| F3 | The app's approval stayed in place after Thursday's password reset and session sign-out. Thursday's response checked inbox rules but not approved apps, so the intruder kept access. | App still approved on Monday; fraudulent mail sent Friday | High |
| F4 | The fraudulent payment requests came from the CFO's real mailbox, not a look-alike address, which is why accounts payable trusted them. | Accounts payable; CFO's denial | High |
| F5 | The same app was approved on the payroll manager's account, so this was a campaign, not a one-off. | Email team, 8:44 AM | High |
| F6 | The CFO's laptop doesn't appear to be involved. | Scan clean so far | Medium: scan not complete |
| F7 | The unknown sign-in got past MFA, but how was not established. | MFA on; sign-in succeeded | High that it happened; method unknown |

**Not established during the exercise:**

- The unknown sign-in's address and location, and how it got past MFA
- The fraudulent bank account details, and whether the $62,000 was recovered
- What mail was read, and whether payroll data was taken
- Whether the second person who clicked was compromised
- Whether anyone else approved the app
- Whether the Friday-night bank change for the second vendor was made

## 5. Root cause and entry point

**Entry point:** a phishing page that captured the CFO's credentials on Thursday 10 December, followed by approval of a rogue mail app that gave the intruder access independent of the password.

**Contributing causes:**
- The first response checked inbox rules but not approved apps, so the intruder's persistence survived the password reset.
- Users could approve an app with mail read and send permissions on their own.
- Accounts payable accepted bank-detail changes by email without calling the vendor or requester at a known number.

**Not established:** how the sign-in got past MFA.

## 6. Containment, eradication and recovery

### Decision log

My orders as technical lead, in order. Wording is cleaned up; what was ordered is unchanged.

| # | Order | Why | Outcome |
|---|---|---|---|
| 1 | "The CFO has been compromised. Reset the account password and revoke all sessions. Look for any new inbox rules. If none of that checks out, there's something on their endpoint and we need to investigate it. See if there are any unknown logins for the account. Check for any persistence, including Microsoft Graph webhooks. See if anyone else got the phishing email. Cancel the payment until someone has spoken to the CFO face to face about it." | A reset alone had already failed once, so look for what survives a reset: apps, webhooks and the endpoint. Stop the money first, and confirm the request through a channel the intruder can't control. | Payment canceled (8:22 AM); CFO confirmed in person (8:25 AM); rogue app found (8:40 AM); other recipients identified (8:44 AM). |
| 2 | "Record all evidence, and remove those apps immediately. Reset the payroll manager's password and revoke their sessions as well. Can we recall that payment or call the bank to cancel it? Anyone who clicked the email, we need to look for signs of compromise. We need forensic images of the machines, and then they need to be reimaged." | Preserve evidence before removing the persistence; contain the second compromised mailbox; start recovering the lost money. I handed the payment recall to finance and legal, which is their call, not security's. | App removal and the payroll manager's reset ordered; recall handed to finance and legal; checks on the other clicker ordered. |

### Actions taken

| Action | Who | When |
|---|---|---|
| $480,000 payment canceled | Accounts payable | 8:22 AM |
| Requests confirmed false in person | CFO | 8:25 AM |
| CFO password reset, sessions ended, inbox rules checked, laptop scanned | Analyst | By 8:40 AM |
| Rogue app removed from the CFO and payroll manager accounts | Ordered by me; completion not recorded | After 8:44 AM |
| Payroll manager password reset and sessions ended | Ordered by me | After 8:44 AM |
| Recall of the $62,000 | Handed to finance and legal | After 8:44 AM |

### Still required before closure

1. **Entry:** find out how the sign-in got past MFA; block the phishing site and sender.
2. **Accounts:** block "Mail Backup Pro" for the whole organization and search every account for it, not only the two known; check the second clicker; review all app approvals with mail permissions.
3. **Systems:** finish the CFO's laptop scan; forensic images, then reimage, for the machines involved.
4. **Data:** use the mailbox audit logs to find what the intruder read and sent from both mailboxes, especially payroll data; confirm whether the Friday-night bank change for the second vendor was acted on.
5. **Watch:** monitor both mailboxes and app approvals for 30 days; hold all vendor bank-detail changes for phone confirmation until closure.

## 7. Indicators of compromise

| Type | Indicator | Context |
|---|---|---|
| App | "Mail Backup Pro" | Rogue mail app with read and send permissions and a webhook |
| Behavior | App approved within two minutes of an unknown sign-in | Pattern to search for across all accounts |
| Email | Phishing email to seven staff | Lure and sender not recorded in the exercise |
| Email | Bank-detail change requests sent from an executive's real mailbox | Business email compromise pattern |
| Financial | Fraudulent "new account" | Bank details not recorded in the exercise |
| Network | Address of the unknown sign-in | **Not recorded during the exercise** |

## 8. MITRE ATT&CK mapping

| Tactic | Technique | Evidence |
|---|---|---|
| Initial Access | T1566 Phishing | Credential phishing page |
| Initial Access, Persistence | T1078.004 Valid Accounts: Cloud Accounts | Sign-in with the CFO's stolen credentials |
| Credential Access | T1528 Steal Application Access Token | Rogue app approved for mail access |
| Collection | T1114.002 Email Collection: Remote Email Collection | App with mail read permission and a webhook |
| Impact | T1657 Financial Theft | $62,000 paid; $480,000 attempted |

## 9. What I'd do differently

Looking back at my own calls as technical lead:

1. **Block the app everywhere, not account by account.** I ordered the app removed from the two accounts we knew about. The moment it turned up on a second account, it was a campaign. I'd block it for the whole organization and search every account for it in the same order.
2. **Search the whole organization for the sign-in, not one account.** I asked for unknown logins on the CFO's account. I'd take the unknown sign-in's address and search every account's sign-ins for it, since the same intruder reached at least two people.
3. **Freeze payment changes until closure.** I stopped the one payment I knew about. With a second fraudulent bank change already sent on Friday night, I'd ask the controller to have finance hold all vendor bank-detail changes for phone confirmation until the incident is closed.
4. **Name the evidence I want, not just "record all evidence".** I'd ask specifically for the mailbox audit logs from both accounts before the app is removed, because they're the only way to tell what was read and whether payroll data left.

## 10. Lessons learned and recommendations

| # | What happened | Recommendation | Owner |
|---|---|---|---|
| 1 | Thursday's response checked inbox rules but not approved apps, so the intruder kept access for four days. | Add approved apps, webhooks and mail forwarding to the compromised-account checklist, next to password reset and session revocation. | Security |
| 2 | Users could approve a mail app with read and send permissions on their own. | Require admin approval for apps that request mail or file access. | IT (identity) |
| 3 | Bank-detail changes were accepted by email. | Confirm every vendor bank-detail change and urgent payment request by phone at a number already on file, never one in the email. | Finance |
| 4 | The app was removed from two accounts, with no organization-wide block or search. | When a malicious app is found, block it for the whole organization and search every account for it. | Security |
| 5 | The sign-in got past MFA. | Phishing-resistant MFA for executives, finance and payroll staff; alert on app approvals right after a risky sign-in. | IT and security |
