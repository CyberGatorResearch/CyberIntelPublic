# PaperCut NG/MF: exposure and indicator checks (December 2026)

> **⚠️ AI-generated and untested.** These BigFix relevance expressions were
> generated using AI. They may contain errors and have not been run in any
> BigFix deployment. Evaluate them in the Fixlet Debugger or WebUI Query
> against a few test endpoints, and confirm the results by hand, before you
> use them in a Fixlet, Analysis or report.

- **Brief item:** [2026-12-31 weekly brief, item 1](../../briefs/2026-12-31-weekly-brief.md#1-papercut-ngmf-chained-zero-days)
- **Primary sources:**
  - PaperCut, NG/MF Security Bulletin (29 Dec 2026):
    https://www.papercut.com/kb/Main/papercut-ng-mf-security-bulletin-29-dec-2026/
  - NVD: https://nvd.nist.gov/vuln/detail/CVE-2026-160619
- **Fixed versions (per PaperCut):** 26.0.8 for 26.x, 25.0.15 for 25.x.
  24.x and earlier have no fix and must move to 26.0.8.
- **All checks are read-only.** Nothing here changes an endpoint.

## 1. Windows: PaperCut NG/MF installed below a fixed version

Returns `True` on a Windows endpoint where an Add/Remove Programs entry for
PaperCut NG or PaperCut MF reports a version below 25.0.15, or a 26.x version
below 26.0.8.

```
exists (keys of key "HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall" of native registry) whose (exists value "DisplayName" of it AND (value "DisplayName" of it as string as lowercase starts with "papercut ng" OR value "DisplayName" of it as string as lowercase starts with "papercut mf") AND exists value "DisplayVersion" of it AND (exists ((preceding text of first " " of (value "DisplayVersion" of it as string & " ")) as version) whose (it < "25.0.15" as version OR (it >= "26" as version AND it < "26.0.8" as version))))
```

**What it misses or assumes:**

- It assumes the uninstall entry's `DisplayName` starts with "PaperCut NG" or
  "PaperCut MF" and that `DisplayVersion` starts with a dotted version number.
  Neither has been confirmed for every release. Check a known server first.
- It reads only the 64-bit registry view. Add the same check against
  `HKEY_LOCAL_MACHINE\SOFTWARE\WOW6432Node\...` if you have 32-bit installs.
- Site Servers and secondary print servers may register under different names.
- Servers with no uninstall entry (manual or scripted installs) are missed.
- Linux and macOS servers are not covered by this check.

## 2. Windows: JAR files in server\lib-ext (indicator of compromise)

Returns `True` when the `server\lib-ext` folder of a default PaperCut install
holds any `.jar` file. PaperCut lists unexpected plug-ins in this folder as an
indicator of compromise and says it usually holds no `.jar` files.

```
exists files whose (name of it as lowercase ends with ".jar") of folders "server\lib-ext" of folders ("C:\Program Files\PaperCut MF"; "C:\Program Files\PaperCut NG")
```

## 3. Linux: JAR files in server/lib-ext (indicator of compromise)

Same check for the default Linux install location.

```
exists files whose (name of it as lowercase ends with ".jar") of folder "/home/papercut/server/lib-ext"
```

**What checks 2 and 3 miss or assume:**

- They look only at default install paths. Point them at your actual install
  directory if it differs.
- A `True` result is a lead, not proof. Some sites install legitimate
  extensions here. Compare file names and dates with your change records.
- An attacker who removed their files afterwards will not be found.
- PaperCut's other indicators (unexpected accounts, scan actions, Site Servers,
  log messages, outbound connections) are not covered and need log review.

## Suggested use

Use check 1 as the relevance of an Analysis or a read-only Fixlet that flags
servers to upgrade. Use checks 2 and 3 as Analysis properties to triage
servers for investigation. Do not use any of these as an action to delete
files.
