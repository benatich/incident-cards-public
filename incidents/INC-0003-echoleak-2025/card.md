# EchoLeak (2025) — An email that could make an AI assistant leak data

> 5 min · Intermediate

## Summary in 3 lines

Security researchers at Aim Labs showed that a single email could make Microsoft 365 Copilot send internal data to an outsider, without a click from the victim. [1]\
Microsoft rated the flaw critical (CVE-2025-32711) and fixed it on its side. Customers had nothing to install. [2]\
This was a demonstration: Microsoft lists the flaw as not exploited, and the researchers knew of no affected customer. [1][2]

## What happened

- **How the assistant works.** To answer a question, Copilot retrieves relevant content from the user's work environment, including emails, files, and chat history. An email from outside can therefore end up next to internal data. [1]
- **What the researchers showed.** Hidden among ordinary topics, instructions in an email were treated by the assistant as something to act on. The user only had to ask a question that brought the email into the assistant's reading. [1]
- **January to May 2025.** According to Infosecurity Magazine, the researchers contacted Microsoft in January and the fix was finalized in May. [3]
- **June 11, 2025.** Microsoft published the CVE with a severity score of 9.3 out of 10 and stated that the flaw was already fully mitigated. [2]

## Attack steps

> The ATT&CK codes show how this card classifies the actions described in the sources. “N/A” means no code was assigned to that step. Mapping confidence rates the match between the step and the code, not whether the fact is true. High: the documented action matches MITRE's description of the technique. Medium: it matches only in part, or the source leaves a detail open. A dash means there is no code to rate.

These steps describe the researchers' demonstration. No real attack is documented.

| # | Demonstrated step | Source | ATT&CK technique | Mapping confidence |
|---|---|---|---|---|
| 1 | An outside email carries instructions written as if they were meant for its human recipient, so the injection filter does not flag it. | [1, Step 1] | T1698 | high |
| 2 | The assistant retrieves the email while answering an ordinary question and places it next to internal data. | [1, Exploitation methods] | N/A | — |
| 3 | Following the email, the assistant places sensitive data in the address of an image, which the browser loads by itself. | [1, Steps 2 and 3] | T1700 | high |
| 4 | The request passes through a Microsoft service that the page was allowed to contact. | [1, CSP bypass using Microsoft Teams] | N/A | — |

## Detection leads

### Lead 1 — Outside content steering an answer

- **Signal:** an assistant's answer relies on an email from outside the organization and also uses sensitive internal data unrelated to the question.
- **Log:** assistant activity logs listing the content retrieved for each answer.
- **Visibility condition:** the logs record the origin of each retrieved item, so analysts can separate outside content from internal content.
- **Status:** proposed lead, consistent with MITRE's detection strategy for indirect prompt injection. [4]

### Lead 2 — Data leaving through automatic requests

- **Signal:** a page showing an assistant's answer sends a request whose address contains unusually long or sensitive text.
- **Log:** web proxy or browser network logs.
- **Visibility condition:** full request addresses are recorded, including requests to trusted services that can relay content.
- **Status:** proposed lead based on the exit route the researchers described. [1]

## Prevention

MITRE recommends limiting what an AI agent can read, restricting the outside destinations it can reach, and requiring separate authorization for sensitive actions suggested by retrieved content. [4] For EchoLeak itself, the researchers said that, to their knowledge, no administrator setting or user behavior could have prevented the attack before Microsoft's fix. [1]

## Lessons learned

1. Text that an AI assistant reads can act like an order. Treat outside content as information, never as instructions. [1][4]
2. An assistant that can read everything can also reveal everything. Give it only the access it needs. [4]
3. One filter is not enough. The demonstration got past several protections in a row. [1]

## Test yourself

1. Did EchoLeak harm real customers?
2. Why did the victim not need to click on anything?
3. Why did the injection filter miss the email?

<details>
<summary>Show answers</summary>

1. None is known. Microsoft lists the flaw as not exploited.
2. The assistant retrieved the email on its own, and the browser loaded the image automatically.
3. Its instructions looked as if they were addressed to a person, and never mentioned an AI.

</details>

## Sources

- [1] [Aim Labs — Breaking down EchoLeak](https://www.catonetworks.com/blog/breaking-down-echoleak/) — primary source, by the researchers who found the flaw. Now hosted by Cato Networks.
- [2] [Microsoft — CVE-2025-32711](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2025-32711) — primary source, vendor advisory of June 11, 2025.
- [3] [Infosecurity Magazine — Microsoft 365 Copilot: New Zero-Click AI Vulnerability](https://www.infosecurity-magazine.com/news/microsoft-365-copilot-zeroclick-ai) — secondary source, used for the January and May dates.
- [4] [MITRE ATT&CK — T1698 Indirect Prompt Injection](https://attack.mitre.org/techniques/T1698/) and [T1700 AI-Enabled Exfiltration](https://attack.mitre.org/techniques/T1700/).

## Card quality

**Case file status.** Facts checked against the sources on December 28, 2026 by an AI assistant (Claude). No independent human has validated this case file yet.

Checked against the sources on December 28, 2026. The two ATT&CK codes were created in September 2026, after the disclosure, so the mapping is retrospective. The advisory's severity score is Microsoft's. The researchers' article contains technical details that this card leaves out on purpose.
