# CyberIntelPublic

<p align="center">
  <img src="images/cyberintelpublic-banner.jpeg" alt="CyberIntelPublic by CyberGator Research: weekly cyber threat briefings and starter Sigma and BigFix detections" width="600">
</p>

> **⚠️ AI-generated content.** Every brief and detection in this repository is
> generated using AI. It may contain errors, omissions or outdated information.
> Detections are **untested**. Verify everything against the cited primary
> sources, and test in a non-production environment, before you act on it.

A lightweight, public, weekly digest of new cyber threats, with starter
detection content.

## What's here

| Folder | Contents |
| --- | --- |
| [`briefs/`](briefs/) | The weekly **Top New Cyber Threats** brief |
| [`detections/sigma/`](detections/sigma/) | Sigma rules for top items in the current brief |
| [`detections/bigfix/`](detections/bigfix/) | BigFix relevance / fixlet content for top items in the current brief |

## The weekly brief

A new brief is published once a week, on Saturdays. Each brief covers:

- The **top 10 new items** from the past week across threat actors,
  vulnerabilities and exploits.
- **Global scope**, with a focus on issues affecting organizations in the
  **United States and Canada**.
- **Not industry specific.** When an item targets or mainly affects a
  particular industry, the brief notes it.
- Written in **English**, with links to the public primary sources for each item
  (vendor advisories, CISA/CCCS alerts, CVE records, researcher write-ups).

Where practical, the top items get matching Sigma and BigFix detections in
[`detections/`](detections/).

## Archive convention

The top level of each folder holds only the **current** content. When a new
brief or detection set is published, the previous one is moved into the
matching `archive/` folder:

- `briefs/` → `briefs/archive/`
- `detections/sigma/` → `detections/sigma/archive/`
- `detections/bigfix/` → `detections/bigfix/archive/`

Nothing is ever deleted. Every past brief and detection stays available in the
archive.

## Scope and sourcing

- **Defensive use only.** This repository describes threats so defenders can
  find and stop them. It contains no exploit code.
- **Public sources only.** All content is drawn from publicly available
  information, and each item cites its sources.

## Disclaimer

This content is provided "as is", without warranty of any kind, and is
generated using AI. It is not professional security advice. Always confirm
details with the original sources and your own testing before making
operational decisions.

## License

[MIT](LICENSE) © 2026 Ken Buckler
