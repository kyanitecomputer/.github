# Security Policy

This policy applies to every repository in the
[Kyanite](https://github.com/kyanitecomputer) organization that does not carry
its own `SECURITY.md`.

## Supported versions

The stack is **experimental** and pre-1.0. Only the latest commit on the default
branch of each repository is supported. There are no backports or long-term
support branches yet.

## Reporting a vulnerability

**Please do not open public issues for security problems.**

Report privately using either:

- GitHub's **"Report a vulnerability"** button under the affected repository's
  **Security** tab ([private vulnerability reporting](https://docs.github.com/en/code-security/security-advisories/guidance-on-reporting-and-writing-information-about-vulnerabilities/privately-reporting-a-security-vulnerability);
  preferred), or
- email **security@kyanite.computer**, for example without a GitHub account.

Please include:

- the affected repository and version/commit,
- a description of the issue and its impact,
- steps to reproduce or a proof of concept,
- any relevant logs, crash output, or hardware/target details.

## What to expect

| Step | Target |
| ---- | ------ |
| Acknowledgement | 3 business days |
| Triage: confirmed or not, severity, affected commits | 10 business days |
| Fix on the default branch | 30 days for critical and high severity, 90 days otherwise |
| Public disclosure | when the fix is released, and at the latest 90 days after the report |

We will keep you informed at each step. If a fix needs longer, for example
because it depends on an upstream project or on hardware, we agree a new date
with you. If the issue is already being exploited, we disclose sooner.

## Disclosure and advisories

We practice coordinated disclosure along
[ISO/IEC 29147](https://www.iso.org/standard/72311.html) (disclosure) and
[ISO/IEC 30111](https://www.iso.org/standard/69725.html) (handling): please do
not publish details before the fix is out or the agreed date has passed.

- Advisories are published as
  [GitHub Security Advisories](https://docs.github.com/en/code-security/security-advisories)
  on the affected repository.
- We request CVE IDs from GitHub, the CVE Numbering Authority (CNA), through
  the advisory; GitHub reviews each request and can reserve the ID before
  publication.
- Machine-readable advisories (CSAF, OpenVEX) are planned.
- Credit is given to reporters who wish to be named. There is no bug-bounty
  program at this time.

Vulnerabilities in a third-party dependency belong to that project; report them
there first. Tell us as well if Kyanite software is affected.

## EU Cyber Resilience Act

This policy is also Kyanite's coordinated vulnerability disclosure policy and
contact point for the Cyber Resilience Act
([Regulation (EU) 2024/2847](https://eur-lex.europa.eu/eli/reg/2024/2847/oj)).
Actively exploited vulnerabilities and severe incidents affecting Kyanite
software are notified to the designated CSIRT and ENISA within the Act's
deadlines (Article 14):

| Report | Actively exploited vulnerability | Severe incident |
| ------ | -------------------------------- | --------------- |
| Early warning | 24 hours after we become aware | 24 hours after we become aware |
| Notification | 72 hours after we become aware | 72 hours after we become aware |
| Final report | 14 days after a fix or mitigation is available | 1 month after the notification |

Affected users are informed of the issue and of the fix or mitigation as soon
as possible. Security fixes are free of charge.
