# SC-500 - Implementing End-to-End Security Controls for Cloud and AI Workloads

Exam config for the SC-500 study agent. Read this first when SC-500 is active.

Credential: **Microsoft Certified: Cloud and AI Security Engineer Associate**.
Level: Intermediate. Checked December 7, 2026: the certification page does not
label the credential beta and lists a 120-minute assessment. The study guide
states that 700 or greater is required to pass and links a Practice Assessment
on AI Skills Navigator. Re-check status and scheduling details before a sprint.

The audience profile expects practical Azure and hybrid administration
experience across compute, networking, and storage, strong Microsoft Entra ID
familiarity, and familiarity with Microsoft 365 administration.

## Domains (current published skills outline, checked 2026-12-07)

1. **Manage identity, access, and governance** (D1) - 20-25%
2. **Secure storage, databases, and networking** (D2) - 25-30%
3. **Secure compute** (D3) - 20-25%
4. **Manage and monitor security posture** (D4) - 20-25%

## Blueprint catalog

Use [blueprint.json](./blueprint.json) for the complete source-mapped objective
and subskill inventory. All 87 detailed bullets were reconciled against the
English study guide on December 7, 2026, in domain order (22/16/29/20).
The guide does not state an effective outline date; its metadata update on
November 30, 2026 is not an effective-date claim. No future effective outline
was found.

Check `revision`, `verified`, `verification_note`, and source dates before use.
Keep objective and subskill IDs stable across revisions; do not recycle IDs.
Subskills separate named operations and technologies within a published bullet.
Any `derived: true` subskill denotes instructional decomposition, not an
additional official objective. Catalog verification concerns published scope,
not all product behavior or unpublished exam content.

### D1 - Manage identity, access, and governance (20-25%)

- Control privileged access, sign-in conditions, authentication methods,
  application identities, consent, and managed identities with Microsoft Entra ID.
- Protect keys, secrets, and certificates with Azure Key Vault access and
  network controls; detect exposed secrets and enable threat protection.
- Enforce policy and compliance, apply resource locks, manage built-in and custom
  roles, remove excessive permissions, protect backups, and deploy security
  controls through infrastructure as code.

### D2 - Secure storage, databases, and networking (25-30%)

- Secure storage configuration, network access, authorization, and threat detection.
- Apply Azure SQL platform security and auditing; protect database services
  with Microsoft Defender for Databases.
- Control network traffic with network security groups (NSGs), application
  security groups (ASGs), Azure Virtual Network Manager, Azure Virtual WAN,
  virtual private networks (VPNs), and Microsoft Entra Private Access.
- Distinguish private endpoints from Private Link services, configure Azure
  Firewall, and diagnose effective rules with Azure Network Watcher.

### D3 - Secure compute (20-25%)

- Reduce SharePoint data exposure; assess Microsoft Copilot and AI application
  risks with Microsoft Purview Data Security Posture Management (DSPM).
- Protect Copilot Studio agents and Microsoft Entra Agent ID identities,
  investigate their blast radius with Microsoft Defender XDR, and manage
  agents in the Microsoft 365 admin center.
- Apply AI Gateway controls in Azure API Management for Microsoft Foundry,
  enable Defender for AI Service, configure Foundry guardrails, and monitor
  the Data and AI security dashboard.
- Encrypt disks, secure administrative access, extend controls with Azure Arc,
  configure Defender for Servers scanning and endpoint detection and response
  (EDR), harden virtual machines (VMs), and enforce Azure Machine Configuration.
- Protect containers, Azure Functions, Logic Apps, App Service, web applications,
  and back-end application programming interfaces (APIs).

### D4 - Manage and monitor security posture (20-25%)

- Assess posture and compliance with Defender for Cloud; configure workload
  protection and hybrid/multicloud connectors, vulnerability management, and
  external attack surface discovery.
- Configure Microsoft Sentinel workspaces, roles, content, connectors,
  event collection, custom tables, automation, and retention; query Microsoft
  Purview Audit in Defender XDR.
- Configure Microsoft Security Copilot workspaces, permissions, plugins, and
  Microsoft and Security Store agents.

## Authoritative sources

- [SC-500 certification and scheduling](https://learn.microsoft.com/en-us/credentials/certifications/cloud-and-ai-security-engineer-associate/)
- [SC-500 study guide](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/sc-500)
- [Official SC-500T00-A course](https://learn.microsoft.com/en-us/training/courses/sc-500t00)
- [Microsoft Entra documentation](https://learn.microsoft.com/en-us/entra/)
- [Azure Key Vault documentation](https://learn.microsoft.com/en-us/azure/key-vault/)
- [Azure Policy documentation](https://learn.microsoft.com/en-us/azure/governance/policy/)
- [Azure role-based access control (RBAC) documentation](https://learn.microsoft.com/en-us/azure/role-based-access-control/)
- [Azure Backup documentation](https://learn.microsoft.com/en-us/azure/backup/)
- [Azure Storage documentation](https://learn.microsoft.com/en-us/azure/storage/)
- [Azure SQL documentation](https://learn.microsoft.com/en-us/azure/azure-sql/)
- [Azure networking documentation](https://learn.microsoft.com/en-us/azure/networking/)
- [Azure compute documentation](https://learn.microsoft.com/en-us/azure/virtual-machines/)
- [Azure application hosting documentation](https://learn.microsoft.com/en-us/azure/app-service/)
- [Azure API Management documentation](https://learn.microsoft.com/en-us/azure/api-management/)
- [Microsoft Defender for Cloud documentation](https://learn.microsoft.com/en-us/azure/defender-for-cloud/)
- [Microsoft Defender XDR documentation](https://learn.microsoft.com/en-us/defender-xdr/)
- [Microsoft Purview documentation](https://learn.microsoft.com/en-us/purview/)
- [Microsoft Foundry documentation](https://learn.microsoft.com/en-us/azure/foundry/)
- [Microsoft Copilot Studio documentation](https://learn.microsoft.com/en-us/microsoft-copilot-studio/)
- [Microsoft 365 admin documentation](https://learn.microsoft.com/en-us/microsoft-365/admin/)
- [Microsoft Sentinel documentation](https://learn.microsoft.com/en-us/azure/sentinel/)
- [Microsoft Security Copilot documentation](https://learn.microsoft.com/en-us/copilot/security/)

Microsoft Learn governs both published exam scope and Microsoft product behavior.
Follow the study guide's documentation links for individual services not
listed separately above. Verify decisive behavior before presenting a question.
Use the course for explanations and exercises, not to expand the official
blueprint or override newer product behavior. The
[course companion](./material/course/README.md) maps all 12 course paths and
flags verified course-versus-product discrepancies.

## Local sources (lookup order)

1. `exams/sc-500/material/course/` - optional original notes organized by D1-D4.
2. `exams/sc-500/material/cheat-sheets/` - optional original decision frameworks.
3. `exams/sc-500/material/test-exams/` - local-only personal results and score
   reports, never committed.

Local notes are not an answer key. When absent, explicitly flag the lack of a
workspace citation and cite the authoritative Microsoft Learn page.

## Original questions and style

Write original implementation scenarios with explicit constraints, four
plausible A-D options for single-answer items, and per-option explanations
when grading. For multi-select, state how many choices are required.

Emphasize control boundaries: identity versus network access, control plane
versus data plane, posture assessment versus workload protection, and collection
versus response. Explain why a distractor cannot meet the stated constraint.
Use only SC-500 scope and sources; never import another exam's material,
questions, or learning evidence.

Recheck preview-dependent behavior and flag it with the verification date.
Do not treat the absence of a beta label as proof that every tested feature
is generally available.
