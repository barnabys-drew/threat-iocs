# threat-iocs

Domains and IP addresses named in recent public threat reports, in one plain text file: [`iocs.tsv`](iocs.tsv).

**These are leads, not proof.** A program collects them from published reports, and nobody has verified each one.
Reports also mention honest sites (a victim, a service an attacker abused), and addresses get reassigned. Read the
linked report before acting on a match, and don't use this list to block traffic automatically.

## Where they come from

The entries are hosts the authors wrote in defanged form (`evil[.]com`) in posts from
[Cisco Talos](https://blog.talosintelligence.com/),
[Google Threat Intelligence](https://cloud.google.com/blog/topics/threat-intelligence/),
[Microsoft Threat Intelligence](https://www.microsoft.com/en-us/security/blog/topic/threat-intelligence/),
[Unit 42](https://unit42.paloaltonetworks.com/) and [The DFIR Report](https://thedfirreport.com/).
Credit for the research is theirs; this project is not affiliated with any of them.

Well-known services are left out, and entries are meant to drop off 90 days after they were last reported. The first
version was published on 2026-12-29. Automatic daily updates are not running yet.

## Format

Tab separated, one entry per line. `#` starts a comment.

| Column | Example |
|---|---|
| indicator | `evil.example` |
| tier | always `reported` |
| confidence | always `medium` |
| source | the report that named it |
| first listed | `2026-12-29` |

Made for [tapwatch](https://github.com/barnabys-drew/tapwatch), a home network monitor.

## Something here that shouldn't be?

Please [open an issue](https://github.com/barnabys-drew/threat-iocs/issues) with the entry, and it will be removed.
