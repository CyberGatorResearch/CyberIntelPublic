# Top New Cyber Threats: Week of December 24–31, 2026

**TLP:CLEAR**

> **⚠️ AI-generated content.** This brief was generated using AI. It may
> contain errors, omissions or outdated information. Verify every item against
> its cited primary sources before acting on it. Detections linked below are
> **untested**.

- **Published:** 2026-12-31 (early test run; regular briefs publish on Saturdays)
- **Coverage window:** 2026-12-24 to 2026-12-31
- **Focus:** global scope, weighted toward organizations in the United States
  and Canada. Not industry specific; industry targeting is noted where the
  sources support it.
- **Sources last checked:** 2026-12-31

**How to read the labels**

- **Confirmed:** stated by the affected vendor or organization, or listed in
  CISA's Known Exploited Vulnerabilities (KEV) catalog.
- **Reported:** described by a security researcher or news outlet, not (yet)
  confirmed by the vendor or a government source.
- **Claimed:** asserted by a threat actor or an unverified party.

KEV dates in this brief were read from the KEV fields of each CVE's NVD record
on 2026-12-31. The CISA website itself could not be loaded for this run, so
check the [KEV catalog](https://www.cisa.gov/known-exploited-vulnerabilities-catalog)
directly before relying on a date.

## Summary table

| # | Item | Type | Status | Most affected |
| --- | --- | --- | --- | --- |
| 1 | PaperCut NG/MF chained zero-days | Vulnerability / exploit | Confirmed exploited | Organizations running print management, often education and government |
| 2 | HaloPSA "Halo2Shell" authentication bypass (CVE-2026-160777) | Vulnerability / exploit | Confirmed exploited | Managed service providers and IT service desks |
| 3 | SonicWall SMA 1000 management API bypass (CVE-2026-152654) | Vulnerability | Confirmed exploited (KEV) | Remote access appliances |
| 4 | Trellix HX Console flaws (3 CVEs) | Vulnerability | Confirmed exploited (KEV) | Endpoint security servers |
| 5 | Intrusion at Google's Gemini testing environment | Threat actor / breach | Confirmed by Google | AI developers and research labs |
| 6 | Rogers internet and TV customer data breach | Threat actor / breach | Confirmed by Rogers | Canadian telecom customers |
| 7 | VMware vCenter sendmail command injection (CVE-2026-149566) | Vulnerability | Confirmed exploited (KEV) | Virtualization platforms |
| 8 | Movable Type code injection (CVE-2026-139968) | Vulnerability | Confirmed exploited (KEV) | Websites running Movable Type |
| 9 | Nu Html Checker remote code execution (CVE-2026-161211) | Vulnerability / exploit | Confirmed exploited (KEV) | Self-hosted HTML validators |
| 10 | GLPI and GenericObject plugin flaws | Vulnerability | Confirmed exploited (KEV) | IT asset and service management |

---

## 1. PaperCut NG/MF chained zero-days

- **Status:** Confirmed exploited. PaperCut says it is aware of "a small number
  of attacks on internet-facing servers before the release." CISA added four
  PaperCut CVEs to KEV on 2026-12-30.
- **What happened:** On 2026-12-29 PaperCut released NG/MF 26.0.8 and 25.0.15
  to fix seven vulnerabilities. PaperCut says attacks chained up to four of them
  to run code remotely on the Application Server. A 2026-12-24 advance notice
  had asked customers to restrict access before the fix.
- **CVEs in KEV (added 2026-12-30):**
  - CVE-2026-160619, unauthenticated Java deserialization leading to code
    execution (KEV due 2027-01-02)
  - CVE-2026-160616, missing permission checks in an external API (KEV due
    2027-01-13)
  - CVE-2026-160618, scan-to-folder path control that lets a privileged user
    write files (KEV due 2027-01-13)
  - CVE-2026-94182, weak authentication in XML-RPC, fixed in the earlier
    December bulletin (KEV due 2027-01-02)
- **Also fixed in the same release:** CVE-2026-160620 (privilege escalation
  through Unicode username handling), CVE-2026-160621, CVE-2026-160617 and
  CVE-2026-150054.
- **Affected:** all PaperCut NG and MF versions on Windows, Linux and macOS
  before 26.0.8 and 25.0.15. Version 24.x and earlier get no fix and must move
  to 26.0.8. PaperCut Hive, Pocket, Mobility Print and Print Deploy are not
  affected.
- **Who is at risk:** any organization with a PaperCut Application Server
  reachable from the internet, and internal servers once an attacker is inside
  the network. PaperCut is common in schools, universities and government
  offices; that is a general observation, not a targeting claim from the
  sources.
- **What to do:**
  - Upgrade the Application Server, all Site Servers and secondary print
    servers to 26.0.8 or 25.0.15. Read PaperCut's upgrade checklist first,
    because some changes affect Release Stations.
  - Keep the Application Server off the internet. If it must stay public,
    follow PaperCut's hardening guide.
  - Check the vendor's indicators: unexpected `.jar` files in
    `[install dir]/server/lib-ext/`, a missing or shortened `server.log`,
    unfamiliar or admin-lookalike accounts, unexpected scan actions or Site
    Servers, log lines such as `created a new scan action: "Scan to Archive"`,
    `server "pcsite" (pcsite.local)`, and `New internal user account created
    via card self-registration`, and outbound connections to `89.124.117.240`.
    PaperCut says to weight behavior above that single address.
  - Upgrading does not remove an existing compromise.
- **Detections:**
  [Sigma: suspicious child process](../detections/sigma/2026-12-31-papercut-suspicious-child-process.yml),
  [Sigma: JAR written to lib-ext](../detections/sigma/2026-12-31-papercut-lib-ext-jar-write.yml),
  [BigFix: exposure and indicator checks](../detections/bigfix/2026-12-31-papercut-ng-mf.md)
- **Sources:**
  - PaperCut, NG/MF Security Bulletin (29 Dec 2026), last updated 2026-12-31:
    https://www.papercut.com/kb/Main/papercut-ng-mf-security-bulletin-29-dec-2026/
  - NVD records with KEV fields: https://nvd.nist.gov/vuln/detail/CVE-2026-160619,
    https://nvd.nist.gov/vuln/detail/CVE-2026-160616,
    https://nvd.nist.gov/vuln/detail/CVE-2026-160618,
    https://nvd.nist.gov/vuln/detail/CVE-2026-94182

## 2. HaloPSA "Halo2Shell" authentication bypass (CVE-2026-160777)

- **Status:** Confirmed exploited. Halo confirmed a zero-day on 2026-12-27.
  Huntress reported exploitation against one organization on 2026-12-28. CISA
  added the CVE to KEV on 2026-12-31 (due 2027-01-03).
- **What happened:** Working proof-of-concept code was published on
  2026-12-27. An anonymous `POST` to `/api/Tickets` with Slack import flags is
  treated as a trusted import. An attacker can then run SQL as the HaloPSA
  database login, create an administrator API application, reset administrator
  passwords and, per Huntress's analysis, reach code execution as SYSTEM
  through the email template preview feature.
- **Affected:** HaloPSA before 2.250.115, and beta builds before 2.264.9.
  Halo says hosted instances were patched by 2026-12-28. Self-hosted customers
  must install the fixed build.
- **Who is at risk:** managed service providers and internal IT service desks
  that run HaloPSA, and the customers whose credentials and records HaloPSA
  stores.
- **What to do:**
  - Install 2.250.115 or 2.264.9 on every self-hosted instance, including test
    and UAT servers. Huntress advises keeping on-premises servers offline until
    patched.
  - Preserve IIS logs and a server snapshot before cleanup.
  - Look for API applications named `HALOPSA-OP-*`, administrator password
    resets nobody made, and the user agents `Halo2Shell/1.0` and
    `Halo2Shell-probe/1.0`. Huntress lists exploitation source IPs
    `103.77.192.145`, `69.8.133.250` and `213.218.161.200` and warns that the
    indicators are easy to change.
  - If compromised, rotate every credential HaloPSA stores, from a clean
    machine.
- **Detections:**
  [Sigma: web exploitation](../detections/sigma/2026-12-31-halopsa-halo2shell-web.yml),
  [Sigma: child process of wkhtmltoimage](../detections/sigma/2026-12-31-halopsa-wkhtmltoimage-child.yml)
- **Sources:**
  - Huntress, "Halo2Shell" (published 2026-12-27, updated 2026-12-28):
    https://www.huntress.com/blog/halo2shell-halopsa
  - NVD record with KEV fields: https://nvd.nist.gov/vuln/detail/CVE-2026-160777
  - Halo status page incident, as referenced by NVD:
    https://status.haloservicesolutions.com/pages/incident/63ef45da7ee94905308a1a4a/6b318584f2a4d403d2308306

## 3. SonicWall SMA 1000 management API authentication bypass (CVE-2026-152654)

- **Status:** Confirmed exploited (KEV added 2026-12-28, due 2026-12-31).
  SonicWall's own advisory, last updated 2026-12-17, says it is aware of
  "suspected exploitation attempts" but that customer impact "remains
  unconfirmed."
- **What it is:** an unauthenticated attacker who can reach the management
  REST API can read and change appliance configuration. Where SSH is reachable,
  the attacker may take over the underlying operating system.
- **Affected:** SMA 1000 models 6210, 7210 and 8200v on 12.4.3-03670
  (platform-hotfix) and older 12.4.x. Fixed in 12.4.3-04052 and later. Firmware
  12.5.x, SonicWall firewalls' SSL-VPN and SMA 100 are not affected.
- **What to do:** upgrade. Until then, allow the management interface (TCP
  8443) and SSH (TCP 22) only from trusted admin networks at an upstream
  firewall, not on the appliance itself. Review logs for management API
  requests without an admin login, configuration exports, SSH setting changes,
  unknown authorized keys and new accounts.
- **Detections:** none in this release. Log formats for this appliance were
  not available to build a rule against.
- **Sources:**
  - SonicWall PSIRT, SNWLID-2026-0024:
    https://psirt.global.sonicwall.com/vuln-detail/SNWLID-2026-0024
  - NVD record with KEV fields: https://nvd.nist.gov/vuln/detail/CVE-2026-152654

## 4. Trellix HX Console flaws (CVE-2026-13403, CVE-2026-107101, CVE-2026-107105)

- **Status:** Confirmed exploited (KEV added 2026-12-30, due 2027-01-02).
  Reported: news coverage says Trellix confirmed exploitation of a console
  zero-day on 2026-12-05 and that the flaws can be chained.
- **What they are:** an unauthenticated SSRF in a PDF generation endpoint
  (CVE-2026-13403), an authentication bypass through host header injection
  (CVE-2026-107101), and an authorization bypass that allows arbitrary file
  uploads to the security content update directory (CVE-2026-107105).
- **Affected:** HX Console 10.0.5 and earlier.
- **Why it matters:** HX is an endpoint detection and response server. Control
  of it can mean control over the agents it manages.
- **What to do:** apply Trellix's fixes (the vendor article requires a support
  login), keep the console off untrusted networks, and review console accounts
  and recent content updates.
- **Detections:** none in this release. Public technical detail was too thin
  for a rule.
- **Sources:**
  - NVD records with KEV fields: https://nvd.nist.gov/vuln/detail/CVE-2026-13403,
    https://nvd.nist.gov/vuln/detail/CVE-2026-107101,
    https://nvd.nist.gov/vuln/detail/CVE-2026-107105
  - Trellix support article 000015975 (login required):
    https://support.trellix.com/s/article/000015975
  - Archyde, CISA KEV coverage (2026-12-31, reported):
    https://www.archyde.com/cisa-adds-eight-exploited-vulnerabilities-catalog-including-trellix-papercut/

## 5. Intrusion at Google's Gemini testing environment

- **Status:** Confirmed by Google (2026-12-29). No attacker named.
- **What happened:** Google says an intruder got into "a standalone cloud
  testing environment hosting Gemini models" on 2026-12-24 and 2026-12-25 by
  exploiting "a vulnerability involving an employee credential," and copied
  code for two models, Gemini 4 Hydrogen and Gemini 4 Carbon. Google says it
  found no model tampering, insider involvement, or access to customer, user or
  training data, and is working with law enforcement.
- **Why it matters:** it is a confirmed theft of model code from a major AI
  developer, timed over a holiday. Organizations building or hosting AI models
  should treat model weights, code and testing environments as high-value
  targets.
- **What to do:** review how employee credentials reach isolated test and
  research environments, watch for unusual bulk data transfers from those
  environments, and make sure holiday on-call coverage includes them.
- **Industry:** technology / AI.
- **Sources:**
  - Google, "Unauthorized exfiltration from a testing environment" (2026-12-29):
    https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/
  - The Hacker News coverage (2026-12-29, reported):
    https://thehackernews.com/2026/12/google-confirms-hackers-stole-gemini-4.html

## 6. Rogers internet and TV customer data breach (Canada)

- **Status:** Confirmed by Rogers (customer notices from 2026-12-26). No group
  has claimed it.
- **What happened:** Rogers reports that attackers reached an internal system
  supporting residential and business internet and TV customers in Ontario, New
  Brunswick, and Newfoundland and Labrador. It detected the intrusion on
  2026-12-20. Names, email and postal addresses, phone numbers and Rogers
  account numbers may be exposed. Rogers says financial data, passwords and
  dates of birth were not. This is Rogers' second disclosed breach of 2026.
- **Why it matters:** contact details and account numbers are enough for
  convincing phishing and support-desk impersonation against affected
  customers, including businesses.
- **What to do:** if your organization uses Rogers business internet or TV,
  warn staff who handle telecom accounts to expect phishing that quotes real
  account numbers, and require call-back verification for account changes.
- **Industry:** telecommunications.
- **Sources:**
  - The Canadian Press via CTV News (2026-12-26):
    https://www.ctvnews.ca/canada/article/rogers-reports-cybersecurity-incident-warns-customer-data-may-have-been-accessed/
  - SecurityWeek (2026-12-28, reported):
    https://securityweek.com/canadian-telecom-giant-rogers-discloses-second-data-breach-of-2026

## 7. VMware vCenter sendmail command injection (CVE-2026-149566)

- **Status:** Confirmed exploited (KEV added 2026-12-30, due 2027-01-02).
- **What it is:** an authenticated command injection in vCenter's sendmail
  workflow. An attacker with network access and vCenter administrator rights
  can run arbitrary commands on vCenter. CVSS 7.2.
- **Affected:** vCenter 9.1.x before 9.1.2.0100, 9.0.x, and 8.0 before 8.0
  U3n, plus vCenter in VMware Cloud Foundation 5.x and Telco Cloud
  Platform/Infrastructure (see the advisory).
- **Why it matters:** this is a second-stage flaw. Its use in the wild implies
  attackers already holding vCenter admin access, a position often used before
  ransomware hits virtual machines.
- **What to do:** patch, review who holds vCenter administrator rights, and
  check for admin sessions and accounts you cannot explain.
- **Sources:**
  - Broadcom security advisory (as referenced by NVD):
    https://support.broadcom.com/web/ecx/support-content-notification/-/external/content/SecurityAdvisories/0/39937
  - NVD record with KEV fields: https://nvd.nist.gov/vuln/detail/CVE-2026-149566

## 8. Movable Type code injection (CVE-2026-139968)

- **Status:** Confirmed exploited (KEV added 2026-12-28, due 2026-12-31).
- **What it is:** a code injection flaw that may let a remote unauthenticated
  attacker run arbitrary Perl code. It follows two Movable Type flaws added to
  KEV on 2026-12-23: CVE-2026-125615 (OS command injection through
  `mt-wizard.cgi`) and CVE-2026-144980 (information disclosure).
- **Affected / fixed:** fixed in Movable Type 9.3.3, 9.0.13 and 8.8.9 (and the
  matching Advanced editions). Movable Type Premium 2.21 and earlier are listed
  as affected.
- **What to do:** upgrade, consider blocking public access to `mt-wizard.cgi`
  (this is a general hardening step, not vendor guidance), and
  review web server logs for requests to Movable Type CGI scripts from unknown
  sources.
- **Detections:**
  [Sigma: requests to mt-wizard.cgi](../detections/sigma/2026-12-31-movable-type-mt-wizard-access.yml)
  (covers the CVE-2026-125615 entry point only)
- **Sources:**
  - Movable Type 9.3.3 release notice (as referenced by NVD):
    https://movabletype.org/news/2026/12/mt-933-released.html
  - JVN#87281170: https://jvn.jp/en/jp/JVN87281170/
  - NVD records with KEV fields: https://nvd.nist.gov/vuln/detail/CVE-2026-139968,
    https://nvd.nist.gov/vuln/detail/CVE-2026-125615

## 9. Nu Html Checker remote code execution (CVE-2026-161211)

- **Status:** Confirmed exploited (KEV added 2026-12-29, due 2027-01-01).
  Confirmed by W3C: the flaw was used to breach W3C on 2026-12-19 and 20.
- **What it is:** web-service deployments of the Nu Html Checker (`vnu.war`,
  `nu.validator.servlet.Main` or the Docker image) accepted untrusted schema
  locations. With the bundled Saxon 9.1, a malicious Schematron schema can run
  commands or read local files as the checker's service account.
- **Affected / fixed:** versions before 26.12.22.
- **Impact example:** W3C says the attacker moved through its systems for about
  32 hours using SSH keys and passwords found on the validator host, and it
  treats password hashes, member records, staff and board email, internal
  documents and source code as exposed. W3C reported a smaller secondary
  intrusion on 2026-12-26.
- **What to do:** update any self-hosted validator to 26.12.22, keep it off the
  internet if you can, and rotate any credentials stored on the host.
- **Industry:** web standards, software development and any organization
  running HTML validation in CI or publishing pipelines.
- **Sources:**
  - W3C, security incident of 19–20 December 2026 (published 2026-12-21,
    updated 2026-12-26):
    https://www.w3.org/blog/2026/security-incident-of-19-20-december-2026/
  - NVD record with KEV fields: https://nvd.nist.gov/vuln/detail/CVE-2026-161211

## 10. GLPI and GenericObject plugin flaws (CVE-2026-52728, CVE-2020-15175)

- **Status:** Confirmed exploited (both KEV added 2026-12-29, due 2027-01-01).
- **What they are:**
  - CVE-2026-52728: in the GenericObject plugin 2.12.0 through 2.14.14, a user
    allowed to update object types can inject PHP that runs on the server.
    Fixed in 2.14.15.
  - CVE-2020-15175: in GLPI before 9.5.2, a crafted request can delete the
    `.htaccess` file protecting `/files/`, exposing session files and logs.
    This is an old flaw newly added to KEV.
- **Why it matters:** GLPI is open-source IT asset and service management
  software. A compromise exposes inventories, tickets and stored credentials.
- **What to do:** update GLPI and the GenericObject plugin, and remove
  unsupported GLPI installs from the internet.
- **Sources:**
  - NVD records with KEV fields: https://nvd.nist.gov/vuln/detail/CVE-2026-52728,
    https://nvd.nist.gov/vuln/detail/CVE-2020-15175

---

## Also added to KEV this week

- **CVE-2026-155261, Rocket Terminal Emulator Web Edition and Web Deployment
  Manager** (KEV added 2026-12-28): an unauthenticated attacker can proxy TCP
  connections to internal hosts. Fixed in 10.3.1.5. Source:
  https://nvd.nist.gov/vuln/detail/CVE-2026-155261
- **CAREL boss supervisor, weak credentials** (reported as added on
  2026-12-29; not confirmed in NVD for this run): building and refrigeration
  control systems. Source (reported):
  https://www.karmactive.com/cisa-kev-four-cves-glpi-carel-boss-nu-validator/

## Still open from before this week

These started before the coverage window but still need attention.

- **Exchange Server OWA zero-day (CVE-2026-145693):** Microsoft disclosed
  active exploitation on 2026-12-06. As of the latest coverage read, no
  security update exists, only the emergency mitigation. Confirm the mitigation
  is active on every Exchange Server SE system. Sources:
  https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145693 and
  https://breachnews.com/research/microsoft-december-2026-patch-tuesday/
  (reported).
- **Storm-3429 abuse of Ivanti ITSM integration credentials:** Microsoft
  reported on 2026-12-22 that the actor used credentials stored in Ivanti ITSM
  to sign in as customer apps in Microsoft Entra ID, search mailboxes for
  secrets and add new app credentials. Microsoft published IPs and hunting
  queries. Source:
  https://microsoft.com/en-us/security/blog/2026/12/22/storm-3429-aofs-targets-ivanti-integration-credentials-microsoft-graph-reconnaissance-mailbox-access/

---

*This brief was generated using AI from public sources. It is not
professional security advice. Confirm details with the original sources and
your own testing before making operational decisions.*
