<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=26&pause=900&color=6BF178&random=false&width=650&lines=hi%2C+i%27m+h00die" alt="hi, i'm h00die" width="650" />

<br/>

![disclosures](https://img.shields.io/badge/disclosures-12_tracked-blue?style=flat-square)
![ghosted](https://img.shields.io/badge/vendors_ghosted-4-inactive?style=flat-square)
![bounties](https://img.shields.io/badge/bounties-1_paid-FFD700?style=flat-square)

</div>

---

## :wave: whoami

offensive security researcher. i hunt hostile-input bugs - the kind that pop when a
security tool eats attacker-controlled data - and i run responsible disclosure
campaigns against whoever ships them.

- :mag_right: **tool audits** - i point scanners, frameworks and agents at themselves. recent reports: Tenable, Rapid7, Greenbone
- :boom: **CVE PoCs** - weaponized proof-of-concepts in my spare time (see below)
- :cloud: **cloud red team** - AWS / GCP attack paths, role juggling and privilege-escalation mazes
- :radio: **hardware bench** - Flipper Zero + ESP32 counter-surveillance: hunting Flock/ALPR cameras and rogue BLE trackers
- :snake: **languages** - Python first, Ruby for module dev

---

## :satellite: currently tracked disclosures

> score so far: **2 fixed** (1 with a bounty :trophy:) - **2 partially fixed** - **4 ghosted** :ghost: - **3 refused** - **1 pending public writeup**
>
> these are feeding a security conference talk.

| # | target | contacted | outcome | notes |
| --- | -------- | ----------- | --------- | ------- |
| 1 | REDACTED1 | Jun 12, Jul 2 | ![refused](https://img.shields.io/badge/-REFUSED-red) | declined to fix |
| 2 | REDACTED2 | Jul 8, 10, 20 | ![ghosted](https://img.shields.io/badge/-GHOSTED-inactive) | no response |
| 3 | REDACTED3 | Jul 15, Jul 26, Jul 2, Jul 10, Jul 20 | ![ghosted](https://img.shields.io/badge/-GHOSTED-inactive) | no response |
| 4 | REDACTED4 | - | ![pending](https://img.shields.io/badge/-WRITEUP_PENDING-blue) | part of the potential Black Hat Europe talk |
| 5 | REDACTED5 | Jun 21, 26, Jul 10, 20 | ![ghosted](https://img.shields.io/badge/-GHOSTED-inactive) | no response |
| 6 | REDACTED6 | Jun 20, 25, 27, Jul 3, 13, 20 | ![ghosted](https://img.shields.io/badge/-GHOSTED-inactive) | PoCs delivered, then silence |
| 7 | REDACTED7 | May 6, 15, Jun 15, 21, 26, 30 | ![partial](https://img.shields.io/badge/-PARTIAL_FIX-yellow) | some vulns fixed |
| 8 | REDACTED8 | Jun 21, Jul 2, 10, 13, 20, 20, 21 | ![fixed](https://img.shields.io/badge/-FIXED-brightgreen) | vulnerabilities fixed |
| 9 | REDACTED9 | Jul 8 | ![refused](https://img.shields.io/badge/-REFUSED-red) | tickets marked resolved, not interested |
| 10 | REDACTED10 | Jun 27, 29, Jul 2, 10 | ![refused](https://img.shields.io/badge/-REFUSED-red) | tickets closed as resolved/spam |
| 11 | REDACTED11 | Jul 24 | ![bounty](https://img.shields.io/badge/-FIXED_+_BOUNTY_PAID-FFD700) | fixed, bounty paid |
| 12 | REDACTED12 | Sep 27 | ![partial](https://img.shields.io/badge/-PARTIAL_FIX-yellow) | hostile-input audit of a C2 framework; DoS crash-loop finding fixed same-day by the author (verified against the fix commit), more findings in the pipeline |

### fresh submissions

<!-- progress:start -->
> the pipeline: submitted -> acknowledged -> verified -> fixed -> public -> bounty.
> chips fill left to right as stages land - outline means not there yet.

| Submitted | Type | Vendor | CVE | Channel | Status |
| -------- | -------- | -------- | --------- | ----------- | -------- |
| Aug 29 | bypass | Greenbone Security | [06e9e46e](https://github.com/greenbone/gsad/commit/06e9e46e91977efed38e8458a7f282dd42c2caf7) | direct email | ![fixed](assets/progress_greenbone-bypass.svg) |
| Aug 29 | SQLi | Greenbone Security | [4ddc78e0](https://github.com/greenbone/gvmd/commit/4ddc78e0c563149f8275eee07d1c8d327f90d9cb) | direct email | ![fixed](assets/progress_greenbone-sqli.svg) |
| Aug 29 | Confi Change | Greenbone Security | [2929e8fc](https://github.com/greenbone/gvmd/commit/2929e8fc750cfb4ef2ef005d5b8827895e77d3ad) | direct email | ![fixed](assets/progress_greenbone-confi.svg) |
| Sep 5 | DoS | Plex |  | direct email | ![verified](assets/progress_plex-dos.svg) |
| Sep 5 | SSRF | Plex |  | direct email | ![fixed](assets/progress_plex-ssrf.svg) |
| Sep 5 | Auth Bypass | Plex |  | direct email | ![fixed](assets/progress_plex-authbypass.svg) |
| Sep 14 | HTMLi | Tenable | CVE-2026-130022 | HackerOne 4029330 | ![fixed](assets/progress_tenable-4029330.svg) |
| Sep 16 | Malicious Upload | Tenable | (likely) CVE-2026-103947 | ~~HackerOne 4034759~~ Duplicate [4025002](https://hackerone.com/reports/4025002) | ![acknowledged](assets/progress_tenable-4034759.svg) |
| Sep 27 | DoS (crash loop) | Mythic (its-a-feature) | [6477dad8](https://github.com/its-a-feature/Mythic/commit/6477dad87e3451af59b069909e68ea1abdf844d9) | author DM | ![fixed](assets/progress_mythic-dos.svg) |
| Oct 18 | Auth RCE | AdaptixC2 | [GHSA-w4xp-8xrp-7686](https://github.com/Adaptix-Framework/AdaptixC2/security/advisories/GHSA-w4xp-8xrp-7686) | Github Security Advisory | ![submitted](assets/progress_adaptix-rce.svg) |
| Oct 18 | Auth File Write (Limited RCE by host OS family) | AdaptixC2 | [GHSA-hg7v-748c-2xmc](https://github.com/Adaptix-Framework/AdaptixC2/security/advisories/GHSA-hg7v-748c-2xmc) | Github Security Advisory | ![submitted](assets/progress_adaptix-filewrite.svg) |
| Nov 26 | Auth root RCE | Foscam Cameras | | direct email | ![acknowledged](assets/progress_tenable-4034759.svg) |
| Nov 30 |  | Chatwoot | | [GHSA-48hj-v8w8-ffwc](https://github.com/chatwoot/chatwoot/security/advisories/GHSA-48hj-v8w8-ffwc) | ![acknowledged](assets/progress_tenable-4034759.svg) |
| Nov 30 |  | Chatwoot | | [GHSA-m5xw-6f46-wvxg](https://github.com/chatwoot/chatwoot/security/advisories/GHSA-m5xw-6f46-wvxg) | ![acknowledged](assets/progress_tenable-4034759.svg) |
| Dec 5 | Auth root RCE | Foscam Cameras | | Direct Email |  ![submitted](assets/progress_adaptix-rce.svg) |
| Dec 5 | Memory Corruption | Foscam Cameras | | Direct Email |  ![submitted](assets/progress_adaptix-rce.svg) |
| Dec 26 | Unauth DoS | Reolink Cameras | | Ticket # 3272840 |  ![submitted](assets/progress_adaptix-rce.svg) |
| Dec 26 | Unauth DoS | Reolink Cameras | | Ticket # 3272834 |  ![submitted](assets/progress_adaptix-rce.svg) |
<!-- progress:end -->

---

## :boom: CVE playground

Exploits for CVEs I hadn't found elsewhere and developed.

| CVE | PoC |
| ----- | ----- |
| CVE-2026-19626 | [POC-CVE-2026-19626](https://github.com/h00die/POC-CVE-2026-19626) |
| CVE-2026-19679 | [POC-CVE-2026-19679](https://github.com/h00die/POC-CVE-2026-19679) |
| CVE-2026-19681 | [POC-CVE-2026-19681](https://github.com/h00die/POC-CVE-2026-19681) |

## :boom: CVEs Discovered

| CVE | Info |
| ----- | ----- |
| NOCVE-2009 | Addonics NAS Adapter NASU2FW41 bts.cgi DoS |
| NOCVE-2009 | Addonics NAS Adapter NASU2FW41 nas.cgi DoS |
| [CVE-2009-4753](https://nvd.nist.gov/vuln/detail/CVE-2009-4753) | Addonics NAS Adapter NASU2FW41 FTP based DoS |
| NOCVE-2009 | HP Deskjet 6840 firmware XF1M131A reflected XSS |
| NOCVE-2010 | CiviCRM 3.1 < Beta 5 - Multiple Cross-Site Scripting Vulnerabilities |
| NOCVE-2010 | dotProject 2.1.3 XSS / Improper Permissions |
| NOCVE-2017 June, 01 | [Torch router authentication bypass, clear text credentials, and more. CERT VU#118167.](https://github.com/h00die/torch) |
| [CVE-2017-6526](https://nvd.nist.gov/vuln/detail/CVE-2017-6526) | dnaLIMS unauthenticated RCE|
| [CVE-2017-6527](https://nvd.nist.gov/vuln/detail/CVE-2017-6527) | dnaLIMS directory traversal |
| [CVE-2017-6528](https://nvd.nist.gov/vuln/detail/CVE-2017-6528) | dnaLIMS plaintext password storage |
| [CVE-2017-6529](https://nvd.nist.gov/vuln/detail/CVE-2017-6529) | dnaLIMS session hijacking |
| [CVE-2022-34876](https://nvd.nist.gov/vuln/detail/CVE-2022-34876) | VICIdial authenticated SQLi |
| [CVE-2022-34877](https://nvd.nist.gov/vuln/detail/CVE-2022-34877) | VICIdial authenticated SQLi |
| [CVE-2022-34878](https://nvd.nist.gov/vuln/detail/CVE-2022-34878) | VICIdial authenticated SQLi |
| [CVE-2022-34879](https://nvd.nist.gov/vuln/detail/CVE-2022-34879) | VICIdial reflected XSS |
| [CVE-2024-48530](https://nvd.nist.gov/vuln/detail/CVE-2024-48530) | eSoft Planner DoS |
| [CVE-2024-48531](https://nvd.nist.gov/vuln/detail/CVE-2024-48531) | eSoft Planner reflected XSS |
| [CVE-2024-48533](https://nvd.nist.gov/vuln/detail/CVE-2024-48533) | eSoft Planner account enumeration |
| [CVE-2024-48534](https://nvd.nist.gov/vuln/detail/CVE-2024-48534) | eSoft Planner reflected XSS |
| [CVE-2024-48535](https://nvd.nist.gov/vuln/detail/CVE-2024-48535) | eSoft Planner stored XSS |
| [CVE-2024-48536](https://nvd.nist.gov/vuln/detail/CVE-2024-48536) | eSoft Planner incorrect access control |
| [CVE-2026-87690](https://nvd.nist.gov/vuln/detail/CVE-2026-87690) | [Metasploit Dir Traversal to RCE](https://github.com/h00die/CVE-2026-87690-POC) |
| [CVE-2026-102507](https://nvd.nist.gov/vuln/detail/CVE-2026-102507) | [Sliver DoS](https://github.com/h00die/sliver_1.7.7_DoS) |
| [CVE-2026-119764](https://nvd.nist.gov/vuln/detail/CVE-2026-119764) | [Mythic XSS](https://github.com/h00die/mythic_xss/tree/main) |
| [CVE-2026-119317](https://nvd.nist.gov/vuln/detail/CVE-2026-119317) | HackerOne [3971365](https://hackerone.com/reports/3971365) [tns-2026-33](https://www.tenable.com/security/tns-2026-33) |


## :boom: Exploit-DB

https://www.exploit-db.com/?author=1611

---

## :bar_chart: the numbers

<p>
<img height="200" src="assets/stats.svg" alt="github stats" />
<img height="200" src="assets/languages.svg" alt="top languages" />
</p>

<img width="70%" src="https://streak-stats.demolab.com?user=h00die&hide_border=true&background=0D1117&ring=6BF178&fire=FFD700&currStreakLabel=6BF178&sideNums=8B949E&sideLabels=8B949E&currStreakNum=FFFFFF&dates=8B949E" alt="streak stats" />

---

## :handshake: upstream contributions

full list of external repos (not mine) that i've sent PRs to:

<!-- prs:start -->
**593 upstream PRs** to **25 external repos** (repos i don't own), plus **25 collab PRs** in friends' forks

| repo | PRs | merged |
| --- | --- | --- |
| [rapid7/metasploit-framework](https://github.com/rapid7/metasploit-framework) | 530 | 487 |
| [RhinoSecurityLabs/pacu](https://github.com/RhinoSecurityLabs/pacu) | 15 | 15 |
| [HackTricks-wiki/hacktricks-cloud](https://github.com/HackTricks-wiki/hacktricks-cloud) | 9 | 8 |
| [ndepthsecurity/EtherJack](https://github.com/ndepthsecurity/EtherJack) | 6 | 5 |
| [jojoeb16/Python_StockResearch](https://github.com/jojoeb16/Python_StockResearch) | 5 | 5 |
| [DefectDojo/django-DefectDojo](https://github.com/DefectDojo/django-DefectDojo) | 3 | 2 |
| [UberGuidoZ/Flipper](https://github.com/UberGuidoZ/Flipper) | 3 | 3 |
| [nmap/nmap](https://github.com/nmap/nmap) | 3 | 0 |
| [Lucaslhm/Flipper-IRDB](https://github.com/Lucaslhm/Flipper-IRDB) | 2 | 2 |
| [rapid7/metasploit-payloads](https://github.com/rapid7/metasploit-payloads) | 2 | 2 |
| [HavocFramework/Havoc](https://github.com/HavocFramework/Havoc) | 1 | 1 |
| [JakeSwiz/WatchFlock](https://github.com/JakeSwiz/WatchFlock) | 1 | 0 |
| [Jonathan-f8/Cyber_Saturday_Website](https://github.com/Jonathan-f8/Cyber_Saturday_Website) | 1 | 0 |
| [ReconGrunt/FlipDeFlock](https://github.com/ReconGrunt/FlipDeFlock) | 1 | 1 |
| [RogueMaster/flipperzero-firmware-wPlugins](https://github.com/RogueMaster/flipperzero-firmware-wPlugins) | 1 | 0 |
| [UberGuidoZ/Flipper-IRDB](https://github.com/UberGuidoZ/Flipper-IRDB) | 1 | 1 |
| [flipperdevices/flipperzero-firmware](https://github.com/flipperdevices/flipperzero-firmware) | 1 | 1 |
| [hotnops/AWSRoleJuggler](https://github.com/hotnops/AWSRoleJuggler) | 1 | 0 |
| [peass-ng/PEASS-ng](https://github.com/peass-ng/PEASS-ng) | 1 | 0 |
| [rapid7/metasploit-credential](https://github.com/rapid7/metasploit-credential) | 1 | 1 |
| [rapid7/rex-exploitation](https://github.com/rapid7/rex-exploitation) | 1 | 0 |
| [redcanaryco/atomic-red-team](https://github.com/redcanaryco/atomic-red-team) | 1 | 1 |
| [snyk/leaky-vessels-dynamic-detector](https://github.com/snyk/leaky-vessels-dynamic-detector) | 1 | 1 |
| [snyk/leaky-vessels-static-detector](https://github.com/snyk/leaky-vessels-static-detector) | 1 | 1 |
| [tenable/poc](https://github.com/tenable/poc) | 1 | 1 |

### collaborations

metasploit module work usually starts in friends' forks before it lands upstream:

| repo | PRs | merged |
| --- | --- | --- |
| [flakey-biscuits/metasploit-framework](https://github.com/flakey-biscuits/metasploit-framework) | 3 | 3 |
| [madefourit/metasploit-framework](https://github.com/madefourit/metasploit-framework) | 3 | 3 |
| [timwr/metasploit-framework](https://github.com/timwr/metasploit-framework) | 3 | 3 |
| [hkerma/metasploit-framework](https://github.com/hkerma/metasploit-framework) | 2 | 2 |
| [6a6f656c/metasploit-framework](https://github.com/6a6f656c/metasploit-framework) | 1 | 1 |
| [HynekPetrak/metasploit-framework](https://github.com/HynekPetrak/metasploit-framework) | 1 | 1 |
| [Professor-plum/metasploit-framework](https://github.com/Professor-plum/metasploit-framework) | 1 | 1 |
| [egypt/metasploit-framework](https://github.com/egypt/metasploit-framework) | 1 | 1 |
| [h4ng3r/metasploit-framework](https://github.com/h4ng3r/metasploit-framework) | 1 | 1 |
| [hdm/metasploit-framework](https://github.com/hdm/metasploit-framework) | 1 | 1 |
| [mdisec/metasploit-framework](https://github.com/mdisec/metasploit-framework) | 1 | 1 |
| [n00bhaxor/metasploit-framework](https://github.com/n00bhaxor/metasploit-framework) | 1 | 1 |
| [namaenonaimumei/metasploit-framework](https://github.com/namaenonaimumei/metasploit-framework) | 1 | 1 |
| [npm-cesium137-io/metasploit-framework](https://github.com/npm-cesium137-io/metasploit-framework) | 1 | 0 |
| [nsa/metasploit-framework](https://github.com/nsa/metasploit-framework) | 1 | 1 |
| [red0xff/metasploit-framework](https://github.com/red0xff/metasploit-framework) | 1 | 1 |
| [synthsec/metasploit-framework](https://github.com/synthsec/metasploit-framework) | 1 | 0 |
| [wvu/metasploit-framework](https://github.com/wvu/metasploit-framework) | 1 | 1 |
<!-- prs:end -->

<!-- the list above + the stat cards regenerate daily via .github/workflows/stats.yml - no third-party card service -->

---

<div align="center">
<i>no vendors were harmed in the making of this page. they were just politely emailed and called. repeatedly.</i>
</div>
