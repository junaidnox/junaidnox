# Muhammad Junaid

**Cloud security · Identity and access management · Detection engineering**

I study cybersecurity at COMSATS University Islamabad. During two SOC internships, I learned to reconstruct incidents from incomplete evidence. My cloud labs apply that approach to AWS, Microsoft Azure and Huawei Cloud.

[LinkedIn](https://www.linkedin.com/in/junaidnox) · [Email](mailto:junaidasgharkpt@gmail.com)

## Cloud security investigations

[Watch the 21-second Entra walkthrough](https://github.com/junaidnox/entra-signin-review/blob/main/demo.mp4) · [Explore Conditional Access](https://github.com/junaidnox/entra-signin-review/tree/main/conditional-access)

These labs use synthetic records, static manifests and a mocked AWS provider. Each README links to reproducible local tests and scan results.

| Investigation | What the lab demonstrates | Latest commit |
| --- | --- | --- |
| [AWS IAM change review](https://github.com/junaidnox/aws-iam-change-review) | Reconstruct a CloudTrail timeline from four records. Identify the denied request and collapse a duplicate. | [![AWS update](https://img.shields.io/github/last-commit/junaidnox/aws-iam-change-review/main?label=AWS&color=0f766e)](https://github.com/junaidnox/aws-iam-change-review/commits/main/) |
| [Microsoft Entra sign-in review](https://github.com/junaidnox/entra-signin-review) | Distinguish an app-specific retry sequence from an unrelated successful sign-in. Includes a Sentinel KQL query for live validation. | [![Entra update](https://img.shields.io/github/last-commit/junaidnox/entra-signin-review/main?label=Entra&color=0369a1)](https://github.com/junaidnox/entra-signin-review/commits/main/) |
| [Cloud storage guardrails](https://github.com/junaidnox/cloud-storage-guardrails) | Compare anonymous access controls for AWS S3, Azure Blob and Huawei Cloud OBS. Distinguish an absent control from missing evidence. | [![Storage update](https://img.shields.io/github/last-commit/junaidnox/cloud-storage-guardrails/main?label=Storage&color=475569)](https://github.com/junaidnox/cloud-storage-guardrails/commits/main/) |
| [Cloud network labs](https://github.com/junaidnox/cloud-network-labs) | Test an orders database boundary using AWS Terraform, a Huawei VPC model and Kubernetes NetworkPolicy. | [![Network update](https://img.shields.io/github/last-commit/junaidnox/cloud-network-labs/main?label=Network&color=6d28d9)](https://github.com/junaidnox/cloud-network-labs/commits/main/) |

**Try a case.** Two applications record a successful sign-in for the same user. Which success follows three failures for that particular app? [Check the five events](https://github.com/junaidnox/entra-signin-review/blob/main/sample.json) and [compare your decision with the replay](https://github.com/junaidnox/entra-signin-review/blob/main/expected.json).

## More hands-on work

- **[Windows Registry investigation](https://github.com/junaidnox/junaidnox/tree/main/windows-registry-abuse-analysis)** — Analysis of suspicious script behavior and Registry permission changes, with detection ideas and hardening guidance.
- **[Jenkins delivery pipeline](https://github.com/junaidnox/jenkins-lab11/blob/main/Jenkinsfile)** — A Node.js application moves through checkout, build, packaging, staging, testing and deployment.
- **Retail DevSecOps lab, in progress** — I’m using the AWS Containers Retail Sample to study release controls and Kubernetes recovery. The first milestone verifies the Compose configuration for 11 services and limits published ports to the local storefront.

## Security operations experience

**National Cyber Crime Investigation Agency, Islamabad**  
SOC Intern, July–August 2026

Triaged Wazuh and Snort alerts, validated indicators against threat intelligence sources and reconstructed incident timelines. Tuned detection rules and documented investigation procedures.

**Safe City Islamabad Police**  
SOC Intern, July–September 2025

Correlated Wazuh events with MISP indicators, investigated alerts and escalated findings through the SOC workflow.

## Competition and leadership

- **First place, Capital Youth Expo CTF 2026.** Our team solved 17 of 20 challenges and earned 5,650 points. [Team recap](https://www.linkedin.com/feed/update/urn:li:activity:7534317033937833984/)
- **Media Head, Cyber Hacktivators Club.** I helped organize the CUI Tech Fest Fall 2026 CTF. More than 40 teams entered and 25 advanced to the on-site final. [Event recap](https://www.linkedin.com/feed/update/urn:li:activity:7527988023830089728/)

## Education and training

**COMSATS University Islamabad** — BS Cybersecurity, 2023–2027  
[Microsoft Certified: Security, Compliance, and Identity Fundamentals (SC-900)](https://www.linkedin.com/feed/update/urn:li:activity:7487512740853383168/) · ISO/IEC 27001:2022 Information Security Associate · Cisco Networking Academy Ethical Hacker

**Huawei HCIA studies in progress** — Security, Cloud Service, Cloud Computing and Datacom.

My current interests include Microsoft Entra ID, Conditional Access and how network and storage policies interact across clouds.

I’m open to cloud security, DevSecOps and security operations opportunities. [Connect on LinkedIn](https://www.linkedin.com/in/junaidnox).
