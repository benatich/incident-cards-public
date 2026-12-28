# Incident Cards

**Learn cybersecurity through real incidents, one page at a time.**

## [Read on the website](https://benatich.github.io/incident-cards-public/)

Nothing to download. Two manga episodes are ready: *Approve?*, about the 2022 Uber incident, and *Old keys*, about the 2024 Snowflake customer data thefts. The other cases open as case files.

Start with any card below. Each case covers what happened, the techniques that fit the documented activity, and what defenders can learn. The detection sections distinguish observed signals from proposed monitoring.

## Browse the cards

| ID | Incident | Date | Sector | Difficulty | ATT&CK techniques |
|---|---|---|---|---|---|
| INC-0001 | [Uber (2022): MFA fatigue](incidents/INC-0001-uber-2022-mfa-fatigue/card.md) | 2022-09 | Transport / technology | 🟢 Easy | [T1589.001](https://attack.mitre.org/techniques/T1589/001/), [T1621](https://attack.mitre.org/techniques/T1621/), [T1078](https://attack.mitre.org/techniques/T1078/), [T1491.001](https://attack.mitre.org/techniques/T1491/001/) |
| INC-0002 | [Snowflake / UNC5537 (2024): stolen credentials, no MFA](incidents/INC-0002-snowflake-unc5537-2024/card.md) | 2024-04 | Data platform (SaaS) | 🟡 Intermediate | [T1589.001](https://attack.mitre.org/techniques/T1589/001/), [T1078.004](https://attack.mitre.org/techniques/T1078/004/), [T1087.004](https://attack.mitre.org/techniques/T1087/004/), [T1074.002](https://attack.mitre.org/techniques/T1074/002/) |
| INC-0004 | [Axios (2026) — Two malicious releases on npm](incidents/INC-0004-axios-npm-2026/card.md) | 2026-03-31 | Open-source software | 🟢 Easy | [T1078](https://attack.mitre.org/techniques/T1078/), [T1195.001](https://attack.mitre.org/techniques/T1195/001/) |
| INC-0005 | [DGFiP (2026) — Taxpayer records stolen from E-Contact](incidents/INC-0005-dgfip-e-contact-2026/card.md) | 2026-05 | Public administration | 🟡 Intermediate | [T1078](https://attack.mitre.org/techniques/T1078/), [T1119](https://attack.mitre.org/techniques/T1119/) |
| INC-0006 | [WorkOS (2026) — Unusual CRM queries expose a data incident](incidents/INC-0006-workos-internal-tool-2026/card.md) | 2026-10 | Identity and authentication | 🟡 Intermediate | [T1119](https://attack.mitre.org/techniques/T1119/) |

## Found an error?

Open an issue with the card's ID and a source. All content is still under review.

## License

Text and drawings are licensed under [CC BY 4.0](LICENSE-CONTENT.md). Code is licensed under [MIT](LICENSE).

This is an independent educational project, not affiliated with the organizations it covers. MITRE ATT&CK® is a trademark of The MITRE Corporation.
