# Finstock LMS Security Assessment

**Responsible vulnerability disclosure | Web application security | Remediation verification**

This case study documents my security assessment of the Finstock Evarsity learning management system (LMS) under its Open Bug Bounty program. I identified and responsibly disclosed two access-control vulnerabilities, worked with Finstock Evarsity and Wits Technologies Limited during the disclosure process, and independently verified the deployed fixes within an agreed testing scope.

Both findings were confirmed and resolved by the vendor. This public case study was reviewed and approved for publication by the vendor.

## Full technical documentation

[**Read the complete vendor-approved case study (PDF)**](./Finstock_OpenBugBounty_Project_SYEDFADIL_SANITIZED_PUBLIC_FINAL.pdf)

The 34-page report covers target selection, scope, reconnaissance, testing methodology, evidence, security impact, root causes, remediation recommendations, negative test results, independent retesting and formal recognition.

## Confirmed findings

| Finding | Vulnerability | Project risk rating | Outcome |
| --- | --- | --- | --- |
| F-01 | Review workflow identity manipulation / improper access control | Medium | Remediated; independently verified |
| F-02 | Horizontal IDOR / broken object-level authorization in abstract management | High | Remediated; independently verified |

Risk ratings are qualitative assessments from the project, not vendor-assigned severity ratings.

## Objectives and scope

The assessment focused on authentication, authorization and user-data handling within the published Finstock LMS program scope. The objectives were to identify reproducible security weaknesses, explain their impact, recommend fixes and verify remediation with vendor authorization.

Testing was non-destructive and limited to permitted functionality. Authorization-sensitive checks used accounts, records and files under my control. Testing paused during remediation and resumed only for the explicitly authorized verification of the two confirmed findings.

## Methodology

- Reviewed the bug bounty scope and ethical testing requirements.
- Performed low-impact reconnaissance and manual web application security testing.
- Used controlled accounts and data to evaluate authorization and business-logic boundaries.
- Documented reproducible evidence, security impact and remediation recommendations.
- Reported the findings privately and paused testing while the vendor implemented fixes.
- Conducted a narrowly scoped, explicitly authorized remediation retest.

## Responsible disclosure timeline

| Date (2026) | Milestone |
| --- | --- |
| 29 September – 5 October | Initial security assessment |
| 8–9 October | Private vulnerability reports submitted |
| 10 October | Both findings confirmed by the vendor |
| 10 November | Independent remediation verification completed |
| 11 November | Vendor confirmed closure of both findings |
| 19 November | Signed acknowledgement and public Open Bug Bounty recommendation issued |
| 24 November | Vendor approved the final revised public case study for GitHub publication and a LinkedIn project summary |

## Remediation and independent verification

- **F-01:** Review ownership, the one-review rule and notification routing followed the authenticated account; browser-supplied identity and routing values no longer changed those decisions.
- **F-02:** Controlled cross-account requests to view or edit another account's abstract were denied. I stopped after the parent object was blocked; alternative attachment access paths were not independently retested.
- **Closure:** The vendor accepted my verification results on 11 November 2026 and treated remediation verification for both findings as complete.

These outcomes apply to the original behaviors and authorized workflows tested, rather than constituting a comprehensive audit of the platform.

## Recognition

- Formal acknowledgement from Finstock Evarsity and Wits Technologies Limited, included on page 28 of the report.
- [Public Open Bug Bounty recommendation](https://www.openbugbounty.org/researchers/Syed_Fadil/), also included on page 29 of the report.
- Public recognition on Finstock Evarsity's LinkedIn page.

## Skills and tools

- **Technical:** Web application security, authentication and authorization testing, IDOR/BOLA, broken access control, business-logic testing, HTTP analysis and low-impact reconnaissance.
- **Professional:** Vulnerability assessment, evidence evaluation, risk prioritization, responsible disclosure, vendor communication, remediation verification and technical documentation.
- **Tools:** Kali Linux, Nmap, curl and browser Developer Tools.

## Ethical and publication boundaries

Testing was limited to the authorized scope and used controlled accounts and data. The public documentation omits sensitive implementation details and private correspondence. This repository is an educational record of completed, remediated findings; it is not authorization to test the live platform.

## Author

**Syed Fadil Ashraf** — Computer Engineering student, Asia Pacific University (APU), Malaysia

[LinkedIn](https://www.linkedin.com/in/fadil-ashraf-902370340/) · [Open Bug Bounty](https://www.openbugbounty.org/researchers/Syed_Fadil/)
