# 07 · Case Studies & CVEs

Read these like a pilot reads incident reports. Each landmark piece of research teaches something durable about *where medical devices break and why*. Dates/figures are from public reporting and advisories, follow the links for primary detail.

> These are summarized for learning, not as attack recipes. The lesson is in the **class of flaw** and the **disclosure story**, not in reproduction steps.

---

## Implantables & telemetry

### Medtronic "Conexus" telemetry (2019)
Researchers found the proprietary **Conexus** wireless telemetry used between certain Medtronic cardiac implants, home monitors, and programmers **lacked authentication and encryption**, allowing crafted/replayed radio traffic to read or alter device data/settings within RF range.
- Advisory: CISA **ICSMA-19-080-01** (CVE-2019-6538, CVE-2019-6540).
- **Lesson:** proprietary RF is not security. "Physical proximity = authorization" is a broken assumption for implants. Authenticate and encrypt the *link*, not just the app.

### St. Jude Medical / Abbott pacemakers & the MedSec–Muddy Waters episode (2016–2017)
Security firm **MedSec** disclosed vulnerabilities in St. Jude's Merlin@home ecosystem **via a short-seller (Muddy Waters)** rather than the vendor, a controversial break from coordinated disclosure. FDA and ICS-CERT later confirmed issues; Abbott issued firmware updates.
- **Lesson:** two lessons. (1) Home-monitoring hubs and their RF links are real implant attack surface. (2) *How* you disclose matters enormously - this case is the cautionary tale that shaped modern medical CVD norms.

### Insulin pumps - Radcliffe, Barnaby Jack, and J&J Animas OneTouch Ping
A line of research going back to **Jerome Radcliffe** and **Barnaby Jack** (early 2010s) showed wireless insulin pumps could be commanded to alter dosing. Later, **Rapid7** disclosed the **J&J Animas OneTouch Ping** used cleartext/weakly-authenticated RF (R7-2016-07), enabling spoofed remote dosing commands in range.
- **Lesson:** unauthenticated remote-control radio + a device that doses = direct patient-harm path. Protecting the availability and integrity of therapy is what matters most.

### Medtronic MiniMed 508 / Paradigm insulin pumps - when the fix is a new pump (2019)
Medtronic's **MiniMed 508** and the **Paradigm** series (511 through 523/723 and the Paradigm Veo 554/754, including the "K" and "CM" variants) use a proprietary wireless RF protocol to talk to blood-glucose meters, sensor transmitters, and the CareLink USB uploader, and that protocol **does not properly implement authentication or authorization** (CWE-284). An attacker with adjacent RF access can inject, replay, modify, or intercept the traffic, and in the worst case change pump settings and control insulin delivery. What set this case apart was the remediation: rather than a firmware update, Medtronic and the FDA recommended that U.S. patients move to a newer pump model with stronger cybersecurity protections, and the affected pumps were recalled.
- Advisory: CISA **ICSMA-19-178-01** - <https://www.cisa.gov/news-events/ics-medical-advisories/icsma-19-178-01> (CVE-2019-10964, CWE-284, CVSS v3 7.1, vector `AV:A/AC:H/PR:N/UI:N/S:U/C:L/I:H/A:H`); record: <https://nvd.nist.gov/vuln/detail/CVE-2019-10964>. Paired with an FDA safety communication (June 2019).
- **Lesson:** the remediation for a device flaw is not always a patch. When the weakness is an unauthenticated legacy RF protocol baked into fielded hardware, closing it can mean replacing the device - which, for a pump a patient wears around the clock, is a clinical and logistical project, not a Patch Tuesday. When you assess an implantable or wearable, record not just whether a fix exists but whether it can reach the deployed fleet, and treat proprietary, unauthenticated wireless telemetry as a first-class integrity-and-safety surface, because controlling insulin delivery is controlling the patient.

## Infusion pumps

### Hospira / ICU Medical (Billy Rios et al., 2015)
Research into Hospira LifeCare/Symbiq/Plum pumps found issues including the ability to alter drug-library limits and, in some models, reach the pump over the network, leading to an FDA safety communication recommending against continued use of Symbiq.
- **Lesson:** "drug library" limits are a safety control; if you can change them, you can enable an unsafe dose. Network-reachable pumps are high-impact.

### Medfusion 4000 (Scott Gayou, 2017)
Detailed public research + a MQX RTOS RCE on the **Smiths Medical Medfusion 4000** syringe pump, a great, readable end-to-end teardown-to-exploit methodology.
- Research repo: <https://github.com/sgayou/medfusion-4000-research>
- **Lesson:** a model for how to document a full device assessment; also shows RTOS/stack bugs as the path to control.

## Patient monitors & the supply chain

### GE CARESCAPE patient monitoring - "MDhex" (2020)
CyberMDX researcher Elad Luz disclosed six vulnerabilities (collectively **MDhex**) across GE Healthcare's **CARESCAPE** patient-monitoring ecosystem - the CARESCAPE Central Station and CIC/CIC Pro workstations, the B450/B650/B850 bedside monitors, and the ApexPro and CARESCAPE telemetry servers. The common thread was credentials and management services that were never meant to face a hostile network: an SSH private key hard-coded and **shared across the product line** (remote code execution), SMB and VNC credentials that were likewise hard-coded, shared, and in places published in documentation, a remote keyboard/mouse/clipboard control service (Kavoom KM) with no authentication, an unauthenticated software-update path, and a deprecated, known-vulnerable Webmin build.
- Advisory: CISA **ICSMA-20-023-01** (CVE-2020-6961 through CVE-2020-6966). Research: <https://www.forescout.com/research-labs/mdhex-vulnerability/>
- **Lesson:** a shared secret is a fleet-wide secret. One hard-coded SSH key or VNC password reused across an entire product line turns "an attacker reached the clinical VLAN" into "an attacker controls every monitor on it." Enumerate the management services a device exposes (SSH, SMB, VNC, web admin) and treat any credential that ships identical on every unit as already public.

### Contec CMS8000 backdoor (2025)
CISA and FDA warned that **Contec CMS8000** patient monitors (also rebadged, e.g. Epsimed MN-120) contained firmware that **beacons to a hard-coded external IP and transmits plaintext patient data**, plus a function allowing remote file upload/overwrite, effectively a backdoor.
- Advisory: **ICSMA-25-030-01**; CVE-2025-0626, CVE-2025-0683, CVE-2024-12248. CISA fact sheet: <https://www.cisa.gov/resources-tools/resources/contec-cms8000-contains-backdoor>
- **Lesson:** supply-chain/provenance risk is real; always check *what a device talks to by default*. Egress analysis is a core test, not an afterthought.

### BSI ManiMed project (Germany, 2020)
BSI-commissioned assessments of ten networked devices across five categories. Public ERNW write-ups cover, e.g., **HL7v2 injection reaching Philips IntelliVue patient monitors**, **B. Braun infusion-pump (Space) issues**, and insulin-pump telemetry findings.
- Write-ups: <https://insinuator.net/2021/01/manimed-part-1/>
- **Lesson:** a thorough, methodical, coordinated, government-backed study - and proof that clinical protocols (HL7) are an injection surface, not just plumbing.

## Diagnostics & lab instruments

### Illumina Universal Copy Service (UCS) - DNA sequencers (2023)
A line of Illumina **genomic sequencing instruments** shipped with **Universal Copy Service (UCS)**, a bundled background component that moves data off the instrument. CISA and the FDA issued coordinated communications after two flaws were found in it. The first, **binding to an unrestricted IP address** (CWE-1327), let UCS v2.x listen on all interfaces - including ones reachable from the network rather than just the local host. The second, **execution with unnecessary privileges** (CWE-250) in UCS v1.x and v2.x, meant an unauthenticated actor could upload and run code at the operating-system level and then change settings, configuration, or software, or read sensitive data on the instrument. Affected products included the iSeq 100, MiniSeq, MiSeq and MiSeqDx, NextSeq 500/550 and 550Dx, and iScan.
- Advisory: CISA **ICSMA-23-117-01** - <https://www.cisa.gov/news-events/ics-medical-advisories/icsma-23-117-01>. CVE-2023-1968 (unrestricted IP bind, CVSS 3.1 base **10.0**) and CVE-2023-1966 (unnecessary privileges, CVSS 3.1 base 7.4). Vendor: <https://support.illumina.com/downloads/illumina-universal-copy-service-1-0.html>.
- **Lesson:** a diagnostic instrument is a medical device, and its real attack surface is often not the clinical application but the always-running helper service bundled beside it. A background service that binds to every interface and runs with more privilege than it needs turns "on the lab network" into remote, unauthenticated code execution. The patient-safety path runs through the *result*: tampered sequencing or diagnostic output feeds clinical decisions, and genomic data is about as sensitive as PHI gets. Enumerate the background services a device ships with, and the interfaces and privilege level each one runs at - not just the UI you were handed.

## Component-level vulns that hit *many* devices at once

These are why SBOMs exist: one library, many victims.

| Name | Component | Nature |
|---|---|---|
| **URGENT/11** (2019) | VxWorks / IPnet TCP-IP stack | Multiple RCE-class TCP/IP bugs; affected many embedded/medical devices |
| **Ripple20** (2020) | Treck TCP/IP stack | Widespread embedded TCP/IP flaws |
| **SweynTooth** (2020) | BLE SoC stacks | BLE crashes/deadlocks/bypass; flagged by FDA for affected medical devices |
| **Access:7** (2022) | PTC Axeda remote-management agent | Remote code execution / full access in widely-OEM'd agent |

- **Lesson:** test the *bill of materials*, not just the box. A device can be "securely built" and still inherit a fleet-wide vuln from a third-party stack. Cross-reference every SBOM component against NVD/OSV.

## Clinical-protocol & imaging lessons

### DICOM preamble malware (2019)
Researchers showed the **128-byte preamble** of the DICOM file format can carry executable content such that a file is simultaneously a valid medical image *and* a runnable executable, complicating AV and trust.
- **Lesson:** clinical file formats carry parsing and trust assumptions worth testing; "it's just an image" is wrong.

### The Greenbone / ProPublica unprotected-PACS exposure (2019)
A joint investigation by **ProPublica**, German public broadcaster **Bayerischer Rundfunk (BR)**, and vulnerability-analysis firm **Greenbone Networks** found medical image archives sitting on the public internet with no protection at all. Of roughly **2,300** internet-connected PACS that Greenbone catalogued between mid-July and early September 2019, **590 were freely accessible without any authentication** - no password, no encryption - exposing about **24.3 million patient records** across **52 countries** and the **737 million** images linked to them, of which roughly **400 million** could be viewed or downloaded directly. **39** of those servers even served patient data through an unencrypted HTTP web viewer, so in some cases a browser (or a few lines of code) was all it took. The United States held the highest concentration of exposed systems and accounted for around **13.7 million** of those records - roughly **5 million** US patients - some with **Social Security numbers** attached. A Greenbone follow-up 60 days later found the problem had grown rather than shrunk, to about **35 million studies and 1.19 billion images**.
- Primary report: Greenbone Networks, *Unprotected Patient Data in the Internet - A Review* (Nov 2019) - <https://www.greenbone.net/wp-content/uploads/Greenbone_Security_Report_Unprotected_Patient_Data_a_Review.pdf>. Reporting and figures on the ProPublica/BR/Greenbone investigation: <https://www.hipaajournal.com/400-million-medical-images-are-freely-accessible-online-via-unsecured-pacs/>.
- **Lesson:** the biggest DICOM exposure class needs no exploit, just an index. These archives were not "hacked"; they were connected to the internet with authentication switched off - DICOM's DIMSE services and many PACS web front-ends default to trusting the network - so anyone who knew the IP and port could enumerate studies and pull images. Exposure at this scale is a configuration-and-architecture failure, not a software bug, which is why recon - *is this reachable, and does it answer without credentials?* - is the first and highest-yield test against any imaging estate. Before reaching for a clever attack, check whether the front door is simply open.

### DICOMweb puts imaging on the web (2025)
Imaging archives and the cloud imaging services increasingly expose studies over **DICOMweb** - the HTTP/REST profile of DICOM (QIDO-RS query, WADO-RS retrieve, STOW-RS store). The imaging layer then inherits ordinary web and API flaws, reachable with a browser instead of a DIMSE client. Recent, separately reported examples:
- **Orthanc** (widely used open-source DICOM server and lab target): the built-in HTTP API could be reached **without authentication** in affected default configurations. Advisory: CISA ICSMA-25-037-02 - <https://www.cisa.gov/news-events/ics-medical-advisories/icsma-25-037-02> (CVE-2025-0896).
- **MedDream PACS**: **server-side request forgery (SSRF)** in the PACS server. Research: Cisco Talos TALOS-2025-2177 - <https://talosintelligence.com/vulnerability_reports/TALOS-2025-2177> (CVE-2025-24485).
- **dcm4chee-arc-light**: 2025 advisories including unauthenticated study mass-deletion and parser denial-of-service. Advisories: <https://github.com/dcm4che/dcm4chee-arc-light/security/advisories>.
- **Lesson:** DICOM is no longer only a binary protocol on port 104/11112. Its web layer carries the classes you already know from web/API testing - unauthenticated endpoints, broken object-level authorization on the StudyInstanceUID in the URL, SSRF, CORS misconfiguration, and stored XSS through metadata that web viewers render - while the worst case is unchanged: PHI exposure or a tampered study in front of a clinician. If you test imaging, test **DICOMweb**, not only DIMSE.

### Santesoft Sante PACS Server - the web portal is the soft spot (2025)
TXOne Networks researcher Chizuru Toyama, coordinating through CISA, reported a cluster of flaws in **Santesoft's Sante PACS Server** that sit in its **web portal and message handlers** rather than in the imaging store itself. A crafted **HL7 message** could trigger a double-free and crash the server's main thread, taking the archive offline until a manual restart, with **no authentication required** (CVE-2025-53948, CWE-415). The web portal **transmitted credential information in cleartext** (CVE-2025-54156, CWE-319), the advisory's top-rated issue at **CVSS v4 9.1**. A path-traversal bug let a remote user create arbitrary files on the host via imported DCM files (CVE-2025-0572, CWE-22), and two **stored cross-site scripting** issues let injected HTML run in an operator's browser session (CVE-2025-54862 and CVE-2025-54759, CWE-79). All are network-reachable at low attack complexity; the issues are fixed in version 4.2.3.
- Advisory: CISA **ICSMA-25-224-01** - <https://www.cisa.gov/news-events/ics-medical-advisories/icsma-25-224-01> (CVE-2025-0572, CVE-2025-53948, CVE-2025-54156, CVE-2025-54862, CVE-2025-54759). Affected: Sante PACS Server versions prior to 4.2.3.
- **Lesson:** a PACS is more than its DIMSE and DICOMweb endpoints. The management web portal, the HL7 listener, and the file-import path are each first-class attack surface, and the bugs that turn up there are mundane web and parsing classes - cleartext credentials, stored XSS, path traversal, an unauthenticated crash - not imaging-specific exotica. The patient-safety path runs through availability (one unauthenticated HL7 message can take the archive down) and confidentiality (credentials and PHI sent in the clear). Enumerate *every* service a PACS exposes, the operator web portal included, and test each one like the web app it is.

### Philips Vue PACS - the enterprise PACS is a bundle of other people's code (2021)
In 2021 Philips and CISA disclosed **17 CVEs** across the **Vue** product line - **Vue PACS**, **Vue MyVue**, **Vue Speech**, and **Vue Motion** (versions 12.2.x.x and prior; Vue Motion 12.2.1.5 and prior) - a brand-name, commercial enterprise imaging platform rather than an open-source project. What stands out is *where* the critical bugs lived: most were not in Philips' own imaging code but in **outdated third-party components it bundled**. Three of the five **CVSS v3 9.8** issues are in the **Redis** data store (CVE-2018-12326, CVE-2018-11218, CVE-2020-4670), and more bundled components appear further down the list, including **7-Zip** (CVE-2018-10115) and **Oracle Database** (CVE-2012-1708). Philips' own first-party flaws were the mundane web/crypto classes you already test for: **cleartext transmission of sensitive information** (CVE-2021-33022, CWE-319, CVSS 7.5), **insufficiently protected credentials** (CVE-2021-33024, CWE-522), use of a **broken or risky cryptographic algorithm** (CVE-2021-33018, CWE-327), a **key used past its expiration date** (CVE-2021-33020, CWE-324), and **relative path traversal** letting an authenticated user reach files outside the web root through the VideoStream function (CVE-2021-39369, CWE-23). Philips remediated the issues across a series of 12.2.8.x releases.
- Advisory: CISA **ICSMA-21-187-01** (first published July 2021, since revised through Update C) - <https://www.cisa.gov/news-events/ics-medical-advisories/icsma-21-187-01>; representative record: <https://nvd.nist.gov/vuln/detail/CVE-2021-33022>. Affected: Vue PACS/MyVue/Speech versions 12.2.x.x and prior, Vue Motion 12.2.1.5 and prior.
- **Lesson:** a commercial, brand-name imaging platform is not automatically safer than the open-source servers above, and its biggest risks may be inherited rather than written. When one PACS advisory enumerates seventeen CVEs and the critical ones trace back to a bundled Redis, 7-Zip, or Oracle build, the finding is a **supply-chain / SBOM** problem wearing an imaging label - the same lesson as URGENT/11 and Ripple20, applied to the archive at the centre of the imaging estate. Cross-reference the components a PACS ships (data stores, archive utilities, embedded databases, JS libraries) against NVD/OSV, *and* test the vendor's own layer - credential handling, transport encryption, path handling - as the ordinary web app it is.

### HL7 v2's trust problem (ongoing; see ManiMed)
HL7 v2 over MLLP is frequently unauthenticated and unvalidated; crafted messages can spoof orders/results or inject into downstream systems and devices.
- **Concrete example - dcm4chee-arc-light `ADT^A40` patient merge (2026):** CISA **ICSMA-26-288-02** assigned **CVE-2026-105667** to the dcm4che archive's HL7 listener, which in its default configuration accepts `ADT^A40` patient-merge messages without authenticating the sending application (**CWE-306**, CVSS 3.1 7.5 / 4.0 8.7). A remote sender can reassign studies and related workflow records from one patient identity to another, and the archive's unmerge does not reverse the change. Advisory: <https://www.cisa.gov/news-events/ics-medical-advisories/icsma-26-288-02>; record: <https://nvd.nist.gov/vuln/detail/CVE-2026-105667>.
- **Lesson:** integrity of clinical messaging = integrity of clinical decisions. Test it. An unauthenticated administrative message like a patient merge is a direct integrity-and-safety path: the next clinician may be looking at another patient's imaging, and "undo" is not guaranteed.

---

## How to use these

For each case study, write yourself three lines:
1. **What class of flaw** was it (auth, RF, parsing, supply chain, protocol trust…)?
2. **What was the patient-safety path** (how does the bug reach harm)?
3. **How was it disclosed** - and what would *good* disclosure have looked like?

That exercise builds the instincts this field runs on. Keep a running log as you read new **CISA ICSMA** advisories ([06](06-labs-ctfs-and-practice.md)).

### Where to find more, continuously
- **CISA ICS Medical Advisories:** <https://www.cisa.gov/news-events/cybersecurity-advisories>
- **FDA cybersecurity safety communications:** <https://www.fda.gov/medical-devices/safety-communications>
- **NVD / OSV** keyword & component searches.
- Conference archives in [09 · Learning & Community](09-learning-and-community.md).

Next: **[08 · Reporting & Disclosure →](08-reporting-and-disclosure.md)**
