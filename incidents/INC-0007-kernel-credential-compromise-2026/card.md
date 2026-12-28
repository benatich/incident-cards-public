# Kernel (2026) — A credential compromise reaches multiple services

> 5 min · Intermediate

## Summary in 3 lines

Kernel reported unauthorized access involving its logging provider and, later, its hosting provider.\
A customer escalated the issue on November 2. The next day, the same actor reached four servers using a compromised hosting credential.\
Kernel revoked credentials and isolated the affected servers. Its timeline records cryptocurrency mining starting on one development server. [1]

## What happened

- **October 24–27.** Kernel recorded the use of a leaked API key on October 24. On October 27, the same party used that key to reach a staff login at its logging provider. The actor downloaded logs that contained some Kernel API keys and secrets for third-party services used by app deployments. [1]
- **November 2.** A customer escalation at 19:28 UTC appears in Kernel's response timeline. Kernel declared an incident and revoked the API key that evening. It recorded the end of containment for this first incident at 02:00 UTC on November 3. [1]
- **November 3.** At 05:41 UTC, the attacker reached a first server. Kernel linked the same actor to unauthorized access to four servers through a compromised hosting-provider credential. Kernel rotated hosting credentials, took the affected servers offline, and rotated credentials those servers could access. [1]
- **November 4.** Kernel published its notice and reported that the breach affected 0.28% of its customers. Three of the four servers ran customer browser sessions; the fourth was a development server without customer data. Kernel believes the attack was financially motivated and part of a larger cryptomining campaign. [1]

## Attack steps

> The ATT&CK codes show how this card classifies the actions described in the sources. “N/A” means no code was assigned to that step. Mapping confidence rates the match between the step and the code, not whether the fact is true. High: the documented action matches MITRE's description of the technique. Medium: it matches only in part, or the source leaves a detail open. A dash means there is no code to rate.

| # | Documented step | Source | ATT&CK technique | Mapping confidence |
|---|---|---|---|---|
| 1 | A compromised Kernel API key was used to read data from internal profiles. | [1, Timeline] | N/A | — |
| 2 | The actor accessed the logging provider and downloaded logs containing credentials and other secrets. | [1, What happened] | N/A | — |
| 3 | The actor used a compromised hosting-provider account credential to reach four servers. | [1, What happened] | T1078.004 | high |
| 4 | Cryptocurrency mining software started on one development server. Kernel recorded attempted starts on other servers. | [1, Timeline] | T1496.001 | high |

## Detection leads

### Lead 1 — Customer escalation

- **Signal:** a customer escalates a concern involving the service.
- **Log:** customer escalation record and security incident timeline.
- **Visibility condition:** record when the report arrived and route it to the security team.
- **Status:** observed during the incident. Kernel lists the escalation but does not describe what first alerted the customer. [1]

### Lead 2 — Unexpected compute workloads

- **Signal:** an unfamiliar process appears on a server and uses substantially more compute than normal for that workload.
- **Log:** process execution records and server CPU or GPU telemetry.
- **Visibility condition:** collect both event and resource data, and establish normal workloads for each server role.
- **Status:** proposed lead. Kernel confirmed mining activity, but its notice does not say that a resource alert detected it. [1][2]

## Prevention

Based on the reported credential exposure, redact secrets from application logs and limit API keys to the resources they need. Maintain a credential inventory to support revocation across providers. Kernel reported plans to improve scoped keys, network controls, and key rotation. [1]

## Lessons learned

1. Treat logging platforms as sensitive systems. Logs can contain credentials even when the logs were collected for a different purpose. [1]
2. When a credential leaks, check the full scope of the exposure. The attacker returned with a different credential less than four hours after the first containment ended. Kernel revoked credentials at the affected providers and rotated credentials accessible from the servers. [1]

## Test yourself

1. What event on November 2 is recorded in Kernel's response timeline?
2. Why can access to a logging provider affect other services?
3. What telemetry could help spot an unexpected mining process?

<details>
<summary>Show answers</summary>

1. A customer escalation.
2. Logs can contain API keys and secrets used by other services.
3. Process execution records and CPU or GPU usage metrics.

</details>

## Sources

- [1] [Kernel — Public notice of security incident, November 4, 2026](https://www.kernel.sh/blog/public-notice-of-security-incident-nov-4-2026) — primary source. Timeline times are UTC.
- [2] [MITRE ATT&CK — Behavioral detection for compute hijacking](https://attack.mitre.org/detectionstrategies/DET0540/).
- MITRE ATT&CK — [T1078.004 Cloud Accounts](https://attack.mitre.org/techniques/T1078/004/) and [T1496.001 Compute Hijacking](https://attack.mitre.org/techniques/T1496/001/).

## Card quality

**Case file status.** Facts checked against the sources on December 28, 2026 by an AI assistant (Claude). No independent human has validated this case file yet.

Checked against Kernel's notice on December 28, 2026. Kernel linked the logging and hosting activity to the same actor. The notice does not establish whether the hosting credential came from the downloaded logs or how the original API key was compromised. [1]
