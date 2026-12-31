# Detections

> **⚠️ AI-generated and untested.** All detection content in this folder is
> generated using AI. It has **not** been tested in any environment and may
> produce false positives, miss activity, or not work at all. Review, tune and
> test every rule in a non-production environment before deploying it.

Starter detection content for the top items in the current weekly brief, where
a detection is practical.

| Folder | Format |
| --- | --- |
| [`sigma/`](sigma/) | [Sigma](https://github.com/SigmaHQ/sigma) rules (`.yml`) for SIEM / log-based detection |
| [`bigfix/`](bigfix/) | BigFix relevance and fixlet content (`.bes` or `.md`) for endpoint exposure checks |

## File naming

```
detections/sigma/YYYY-MM-DD-<short-slug>.yml
detections/bigfix/YYYY-MM-DD-<short-slug>.bes
```

`YYYY-MM-DD` matches the date of the brief the detection belongs to, and
`<short-slug>` names the item (for example a CVE ID or threat name, in lower
case with hyphens). Each file states that it is AI-generated and links back to
its brief item and primary sources.

## Archive

When a new detection set is published, the previous set moves to the matching
`archive/` folder (`sigma/archive/` or `bigfix/archive/`) with file names
unchanged. Nothing is deleted.
