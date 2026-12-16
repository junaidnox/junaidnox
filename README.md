# Muhammad Junaid

**Multicloud security · Identity and access management · Detection engineering**

I’m a BS Cybersecurity student at COMSATS University Islamabad, graduating in 2027. Two SOC internships taught me to ask what evidence supports an alert. I use the same approach in cloud security labs, checking how access policies behave and what a deployment pipeline can prove about a release.

[LinkedIn](https://www.linkedin.com/in/junaidnox) · [Email](mailto:junaidasgharkpt@gmail.com) · [Explore my cloud security project](https://github.com/junaidnox/cloud-storage-guardrails)

## Featured project

### [Cloud storage guardrails](https://github.com/junaidnox/cloud-storage-guardrails)

**Python / AWS S3 / Azure Blob Storage / Google Cloud Storage**

A storage bucket inherits its organization’s policy. Can we close the access review? My offline checker flags that case for review until the effective policy is available. The sample below shows how the same security objective leads to different checks across clouds.

| Synthetic example | Decision | Evidence |
| --- | --- | --- |
| AWS S3 | **Gap** | One of four bucket-level public access controls is disabled. |
| Azure Blob | **Pass** | The account explicitly disables anonymous blob access. |
| Google Cloud Storage | **Review** | The bucket inherits its policy from a parent resource. |

[Run the example](https://github.com/junaidnox/cloud-storage-guardrails#try-the-review) · [Read the Python checks](https://github.com/junaidnox/cloud-storage-guardrails/blob/main/audit.py) · [Inspect the tests](https://github.com/junaidnox/cloud-storage-guardrails/blob/main/test_audit.py)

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

## Education and training

**COMSATS University Islamabad** — BS Cybersecurity, 2023–2027  
Microsoft SC-900 · ISO/IEC 27001:2022 Information Security Associate · Cisco Networking Academy Ethical Hacker

I’m open to cloud security, DevSecOps and security operations opportunities. [Connect on LinkedIn](https://www.linkedin.com/in/junaidnox).
