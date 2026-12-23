# Qiqing Huang

I find and report security flaws in cellular systems: the basebands inside phones and the software that runs LTE and 5G base stations. My method turns rules that 3GPP specifications state only in prose into concrete negative tests, runs them over the air against real devices, and follows each confirmed finding through vendor remediation and, where needed, standards-body action.

Ph.D. in Computer Science and Engineering, University at Buffalo (2026). M.S. in Security Informatics, Johns Hopkins University (2017).

[![LinkedIn](https://img.shields.io/badge/LinkedIn-qiqing--huang-0A66C2?style=flat)](https://www.linkedin.com/in/qiqing-huang/) [![Google Scholar](https://img.shields.io/badge/Google%20Scholar-profile-4285F4?style=flat&logo=googlescholar&logoColor=white)](https://scholar.google.com/citations?user=SPJQbxQAAAAJ) [![5G Security Atlas](https://img.shields.io/badge/5G%20Security%20Atlas-site-1f6feb?style=flat)](https://qiqingh.github.io/5g-security-atlas/)

**Selected results**

- Sole first author of two papers at flagship security conferences, USENIX Security 2026 and IEEE S&P 2027, each with all three artifact evaluation badges (Available, Functional, Reproduced).
- Nine published CVEs from four CVE Numbering Authorities: MediaTek, Qualcomm, Google and CISA ICS-CERT.
- The vulnerabilities reported in my USENIX Security 2026 paper affect 64 chipset models and over 542 commercially available smartphone models.
- CISA advisory ICSA-26-272-04 for an LTE base station, as sole reporter.
- GSMA CVD-2026-0123 resulted in a liaison statement to 3GPP RAN2.
- Findings credited or acknowledged by Google, Apple, MediaTek and Qualcomm.
- DEF CON 34 main stage talk (2026) and the ACM AsiaCCS 2022 Best Paper Award.

---

## 📄 Publications

- **Correct in Isolation, Broken in Translation: Exploiting Cross-Schema Vulnerabilities in LTE and 5G Base Stations**<br>
  **Qiqing Huang**, Xingyu Wang, Xiaofeng Chen, Hongxin Hu<br>
  *IEEE Symposium on Security and Privacy (**S&P 2027**), Montreal* · **first author**<br>
  🏅 Artifact Evaluation: **Available · Functional · Reproduced**<br>
  [![Artifact](https://img.shields.io/badge/Artifact-Zenodo-1682D4?style=flat-square)](https://doi.org/10.5281/zenodo.22814506)

- **Semantics Over Syntax: Uncovering Pre-Authentication 5G Baseband Vulnerabilities**<br>
  **Qiqing Huang**, Xingyu Wang, Wanda Guo, Guofei Gu, Hongxin Hu<br>
  *35th **USENIX Security Symposium** (2026), Baltimore* · **first author**<br>
  🏅 Artifact Evaluation: **Available · Functional · Reproduced**<br>
  [![USENIX](https://img.shields.io/badge/USENIX-990000?style=flat-square)](https://www.usenix.org/conference/usenixsecurity26/presentation/huang-qiqing) [![arXiv](https://img.shields.io/badge/arXiv-2604.04283-b31b1b?style=flat-square)](https://arxiv.org/abs/2604.04283) [![Artifact](https://img.shields.io/badge/Artifact-Zenodo-1682D4?style=flat-square)](https://doi.org/10.5281/zenodo.17984911)

- **A Zero-Trust Architecture for Connected and Autonomous Vehicles**<br>
  **Qiqing Huang**\*, John Anderson\*, Long Cheng, Hongxin Hu<br>
  *IEEE **Internet Computing**, 27(5), 2023*<br>
  [![DOI](https://img.shields.io/badge/DOI-10.1109%2FMIC.2023.3304893-0066cc?style=flat-square)](https://doi.org/10.1109/MIC.2023.3304893)

- **Understanding and Detecting Remote Infection on Linux-based IoT Devices**<br>
  **Qiqing Huang**\*, Hongda Li\*, Fei Ding, Hongxin Hu, Long Cheng, Guofei Gu, Ziming Zhao<br>
  *ACM **AsiaCCS 2022**, Nagasaki* · 🏆 **Best Paper Award**<br>
  [![DOI](https://img.shields.io/badge/DOI-10.1145%2F3488932.3517423-0066cc?style=flat-square)](https://doi.org/10.1145/3488932.3517423)

- **BYOZ: Protecting BYOD Through Zero Trust Network Security**<br>
  John Anderson, **Qiqing Huang**, Long Cheng, Hongxin Hu<br>
  *IEEE **NAS 2022***

- Towards LLM-Assisted Vulnerability Detection and Repair for Open-Source 5G UE Implementations<br>
  Qiqing Huang\*, Rupam Patir\*, Keyan Guo, Wanda Guo, Guofei Gu, Haipeng Cai, Hongxin Hu<br>
  *FutureG Workshop, NDSS 2025*

<sub>\* equal contribution / co-first authorship</sub>

---

## 🛡️ CVEs

Over-the-air vulnerabilities in commercial 5G basebands, LTE base stations, and open-source cellular stacks: nine published CVEs from MediaTek, Qualcomm, Google and CISA ICS-CERT, one from Huawei's August 2025 security bulletin, and two IDs that are reserved but not yet published.

| CVE | Target | Severity *(as rated by)* | Details |
|---|---|---|---|
| [CVE-2026-55306](https://nvd.nist.gov/vuln/detail/CVE-2026-55306) | Samsung Shannon baseband (Google Pixel 8a) | 🔴 **Critical** *(Google Android Security Team)*; CISA-ADP 7.5 High on NVD | **Published** Sep 2026 |
| CVE-2026-56990 | Samsung Shannon baseband (Google Pixel 8a) | 🟠 **High** *(Google Android Security Team)* | CVE ID reserved; record not yet published |
| [CVE-2026-96274](https://www.cisa.gov/news-events/ics-advisories/icsa-26-272-04) | Baicells Nova 430H eNodeB (**LTE base station**) | 🟠 **8.3 High** *(CISA, CVSS v4.0; v3.1 7.4)* | CISA advisory **ICSA-26-272-04**, Sep 2026 · CWE-248 |
| [CVE-2026-20527](https://nvd.nist.gov/vuln/detail/CVE-2026-20527) | MediaTek 5G baseband (modem) | 🟠 **High** *(MediaTek PSB)* | Oct 2026 · CWE-129 improper array index validation · **55 chipsets** |
| [CVE-2026-20504](https://nvd.nist.gov/vuln/detail/CVE-2026-20504) | MediaTek 5G baseband (modem) | 🟠 **High** *(MediaTek PSB)* | Sep 2026 · CWE-617 reachable assertion · 19 chipsets |
| [CVE-2026-20503](https://nvd.nist.gov/vuln/detail/CVE-2026-20503) | MediaTek 5G baseband (modem) | 🟠 **High** *(MediaTek PSB)* | Sep 2026 · CWE-617 reachable assertion · **57 chipsets** |
| [CVE-2025-54628](https://nvd.nist.gov/vuln/detail/CVE-2025-54628) | HarmonyOS / EMUI communication module | 🟠 **7.5 High** *(NVD, CVSS v3.1)* | Huawei security bulletin, Aug 2025 · CWE-118 |
| [CVE-2025-20703](https://nvd.nist.gov/vuln/detail/CVE-2025-20703) | MediaTek 5G baseband (modem) | 🟠 **High** *(MediaTek PSB)* | Sep 2025 · CWE-125 out-of-bounds read |
| [CVE-2025-20666](https://nvd.nist.gov/vuln/detail/CVE-2025-20666) | MediaTek 5G baseband (modem) | 🟠 **High** *(MediaTek PSB; NVD 7.5)* | May 2025 · CWE-617 reachable assertion |
| [CVE-2025-20644](https://nvd.nist.gov/vuln/detail/CVE-2025-20644) | MediaTek 5G baseband (modem) | 🟠 **High** *(MediaTek PSB)* | Mar 2025 · CWE-1286 |
| [CVE-2025-47384](https://nvd.nist.gov/vuln/detail/CVE-2025-47384) | Qualcomm 5G baseband | 🟠 **High** *(Qualcomm security rating; CVSS 6.5 Medium)* | Mar 2026 · Pre-authentication RRC reachable assertion; patched · CWE-617 |
| CVE-2025-63356 *(reserved)* | OpenAirInterface 5G UE | n/a | Upstream patch merged into the OAI Software Alliance repository; CVE record not yet published |

---

## 📡 Acknowledgments and standards

- **Apple**: acknowledged under Baseband in [About the security content of iOS 27.2 and iPadOS 27.2](https://support.apple.com/en-us/149230). Apple Product Security reproduced three findings on the C1 modem.
- **Google**: Android Security rated two Pixel 8a findings (Samsung Shannon baseband) Critical and one High; the table lists the two that have CVE IDs.
- **MediaTek**: first-named researcher in MediaTek's acknowledgments for all six MediaTek CVEs above.
- **CISA**: sole reporter on advisory ICSA-26-272-04.
- **GSMA CVD-2026-0123**: reviewed by the GSMA CVD Panel of Experts; resulted in a **liaison statement to 3GPP RAN2**.
- **GSMA**: first-named for CVD-2026-0123 and CVD-2025-0110 in the [Mobile Security Research Acknowledgements](https://www.gsma.com/solutions-and-impact/technologies/security/gsma-mobile-security-research-acknowledgements/).
- Bug bounty awards from Google, MediaTek and Qualcomm.

---

## 🎤 Talks and honors

- **DEF CON 34** (Las Vegas, August 2026), main stage talk: *The Compiler That Can't Read: Crashing Every 5G Phone With One Byte*
- AutoDriving CTF, **DEF CON 29** (2021), Team Cacti, University at Buffalo: 5th worldwide and 1st among U.S. teams

---

## 🧩 Service

- Reviewer, **IEEE Transactions on Dependable and Secure Computing** (2024 peer-reviewer certificate)
- **USENIX Security 2024** Artifact Evaluation Committee
- **USENIX ATC 2024** Extended Review Committee
- Reviewer: IEEE/ACM IWQoS 2024, IEEE TrustCom 2022, ISOC VehicleSec 2023, IEEE/ACM ASONAM 2023, IEEE Globecom Workshops 2025, ACM CODASPY Poster Track 2022

---

## 🔧 Interests

Firmware and binary reverse engineering · protocol security and stateful fuzzing · specification-implementation gap analysis · memory safety in native code · OS and systems security · LLM-assisted vulnerability discovery

**Certifications:** OSCP (2019) · CEH (2018) · CompTIA Security+ (2019)

---

## 📚 Currently

Maintaining the [5G Security Atlas](https://qiqingh.github.io/5g-security-atlas/), a public map of the 5G security literature placed on the 3GPP reference-point topology, with per-entry provenance.
