# Incident Response Case Reports

Full incident response reports written from tabletop exercises I worked as **technical lead**: owning the investigation, scope, evidence, analyst tasking and containment recommendations, while a separate incident controller handled approvals, leadership updates and outside notifications.

> **Training exercises, fictional data.** The organizations, systems, accounts, addresses and people in these reports are invented. Calendar dates and time zones weren't part of the exercises; where a report uses them, they were assigned and the report says so.

## Why these reports

Tabletop exercises test judgment: what to contain first, what evidence a reboot would destroy, when an incident is really over. Each report records the decisions I made under time pressure and the reasoning behind them, then is honest about what was missed. Gaps the exercise never answered are reported as unknown, not filled in.

## Reports

| Case | Scenario | Focus |
|---|---|---|
| [IR-2026-02](IR-2026-02-fiber-router.md) | A fiber router mirroring customer traffic to an outside address, driven from a forgotten test server | Network-device evidence, scoping everything the attacker could reach, closure criteria |
| [IR-2026-04](IR-2026-04-cfo-mailbox-fraud.md) | A CFO's mailbox used to redirect vendor payments through a rogue mail app | Persistence that survives a password reset, stopping the money first, cloud app approvals |

More reports in progress: a grid control-room intrusion, a password spray and Kerberoasting case, and ransomware during a storm outage.

## Report structure

Every report follows the same outline:

1. Summary: what happened, impact, current state
2. Scope: systems, accounts and data affected
3. Timeline, with the source of every entry
4. Technical findings, each with a confidence level
5. Root cause and entry point
6. Containment, eradication and recovery: a decision log of my orders and why, plus who did what and when
7. Indicators of compromise
8. MITRE ATT&CK mapping
9. What I'd do differently
10. Lessons learned and recommendations, each with an owner

## How I close an incident

An incident isn't over when the alert stops. I close against five checks:

- **Entry:** how they got in is known, and that path is shut
- **Accounts:** every account they used or created is disabled or secured
- **Systems:** every system they could reach has been checked and restored to known-good
- **Data:** what left the network is known, and legal has been told about any exposure
- **Watch:** a set monitoring period for their indicators and techniques
