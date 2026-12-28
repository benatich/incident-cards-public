# Incident Cards

**Learn cybersecurity through real incidents, one page at a time.**

## [Read on the website](https://benatich.github.io/incident-cards-public/)

Nothing to download. Each case is a manga episode with a small game, a quiz and a sourced case file:

1. [Approve?](https://benatich.github.io/incident-cards-public/episodes/INC-0001.html) Uber, 2022
2. [Old keys](https://benatich.github.io/incident-cards-public/episodes/INC-0002.html) Snowflake customers, 2024
3. [The rigged package](https://benatich.github.io/incident-cards-public/episodes/INC-0004.html) Axios, 2026
4. [The ghost session](https://benatich.github.io/incident-cards-public/episodes/INC-0005.html) DGFiP, 2026
5. [The AI that left the sandbox](https://benatich.github.io/incident-cards-public/episodes/INC-0006.html) WorkOS, 2026
6. [The mole in the machine](https://benatich.github.io/incident-cards-public/episodes/INC-0007.html) Kernel, 2026
7. [The parrot that knew too much](https://benatich.github.io/incident-cards-public/episodes/INC-0003.html) EchoLeak, 2025 (a demonstration, no known victim)

Then try the challenge, an invented story that links episodes 3, 4 and 6: [The raccoon comes back](https://benatich.github.io/incident-cards-public/challenges/three-doors.html).

Start with any card below. Each case covers what happened, the techniques that fit the documented activity, and what defenders can learn. The detection sections distinguish observed signals from proposed monitoring.

## Browse the cards

| ID | Incident | Date | Sector | Difficulty | ATT&CK techniques |
|---|---|---|---|---|---|
| INC-0001 | [Uber (2022): MFA fatigue](incidents/INC-0001-uber-2022-mfa-fatigue/card.md) | 2022-09 | Transport / technology | 🟢 Easy | [T1589.001](https://attack.mitre.org/techniques/T1589/001/), [T1621](https://attack.mitre.org/techniques/T1621/), [T1078](https://attack.mitre.org/techniques/T1078/), [T1491.001](https://attack.mitre.org/techniques/T1491/001/) |
| INC-0002 | [Snowflake / UNC5537 (2024): stolen credentials, no MFA](incidents/INC-0002-snowflake-unc5537-2024/card.md) | 2024-04 | Data platform (SaaS) | 🟡 Intermediate | [T1589.001](https://attack.mitre.org/techniques/T1589/001/), [T1078.004](https://attack.mitre.org/techniques/T1078/004/), [T1087.004](https://attack.mitre.org/techniques/T1087/004/), [T1074.002](https://attack.mitre.org/techniques/T1074/002/) |
| INC-0003 | [EchoLeak (2025) — An email that could make an AI assistant leak data](incidents/INC-0003-echoleak-2025/card.md) | 2025-06 | AI assistant (SaaS) | 🟡 Intermediate | [T1698](https://attack.mitre.org/techniques/T1698/), [T1700](https://attack.mitre.org/techniques/T1700/) |
| INC-0004 | [Axios (2026) — Two malicious releases on npm](incidents/INC-0004-axios-npm-2026/card.md) | 2026-03-31 | Open-source software | 🟢 Easy | [T1078](https://attack.mitre.org/techniques/T1078/), [T1195.001](https://attack.mitre.org/techniques/T1195/001/) |
| INC-0005 | [DGFiP (2026) — Taxpayer records stolen from E-Contact](incidents/INC-0005-dgfip-e-contact-2026/card.md) | 2026-05 | Public administration | 🟡 Intermediate | [T1078](https://attack.mitre.org/techniques/T1078/), [T1119](https://attack.mitre.org/techniques/T1119/) |
| INC-0006 | [WorkOS (2026) — Unusual CRM queries expose a data incident](incidents/INC-0006-workos-internal-tool-2026/card.md) | 2026-10 | Identity and authentication | 🟡 Intermediate | [T1119](https://attack.mitre.org/techniques/T1119/) |
| INC-0007 | [Kernel (2026) — A credential compromise reaches multiple services](incidents/INC-0007-kernel-credential-compromise-2026/card.md) | 2026-10 | Browser infrastructure | 🟡 Intermediate | [T1078.004](https://attack.mitre.org/techniques/T1078/004/), [T1496.001](https://attack.mitre.org/techniques/T1496/001/) |

## Found an error?

Open an issue with the card's ID and a source. The facts in each case file were checked against their sources, and each card gives the date. All content is still under review.

## License

Text and drawings are licensed under [CC BY 4.0](LICENSE-CONTENT.md). Code is licensed under [MIT](LICENSE).

This is an independent educational project, not affiliated with the organizations it covers. MITRE ATT&CK® is a trademark of The MITRE Corporation.
