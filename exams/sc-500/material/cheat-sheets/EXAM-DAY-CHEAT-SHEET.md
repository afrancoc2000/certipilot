# SC-500 Exam-Day Cheat Sheet

**Implementing End-to-End Security Controls for Cloud and AI Workloads**

Original mechanism-first revision notes. Sources checked **2026-12-07**.
Use with [exam.md](../../exam.md) and [blueprint.json](../../blueprint.json);
this is a compact review aid, not a replacement for the complete outline.
No questions, answer keys, personal results, or mastery claims are included.
For official-course summaries, diagram links, and separate original practice,
use the [SC-500T00-A companion](../course/README.md). For every objective, use
the [visual atlas](../course/VISUAL-COVERAGE.html) and
[reusable diagrams](../course/diagrams/README.md); this sheet stays selective.

## D1 - Manage identity, access, and governance (20-25%)

### Root question: which gate must authorize which operation?

```text
Caller -> authentication -> access conditions -> operation permission
       -> network reachability -> service-specific controls -> result
```

These are separate gates, not a guaranteed packet-processing order.
Opening one gate does not open the others. First identify the caller,
target resource, exact operation, access plane, and required scope.

- **Privileged Identity Management (PIM)** controls when an eligible role becomes
  active. Time-bound activation and approval reduce standing privilege.
  Agent eligibility for Azure-resource roles is preview; verify support.
  **Conditional Access** decides whether an access request meets conditions;
  it does not supply a missing resource role. [S2, S3]
- **Multifactor authentication (MFA)** and passwordless authentication concern
  how identity is proven. Passwordless does not mean phishing-resistant:
  Authenticator phone sign-in can still be relayed; passkeys bind cryptographic
  proof to the legitimate sign-in origin. Managed-device restrictions do not
  change that protocol. Enable/enroll methods, then require the appropriate
  strength. Choose **Require MFA or Require authentication strength**, not both
  grant controls in one policy. Agents cannot perform human MFA. [S3, S22]
- **App registration versus enterprise application:** track the application
  definition separately from its tenant-local service principal. Inspect OAuth
  permission grants and consent, not just whether the app exists. [S1, S4]
- **Managed identities** obtain Microsoft Entra tokens without application-managed
  credentials. The target must still support that authentication and authorize
  the identity. System-assigned identity lifetime follows its resource;
  user-assigned identity lifetime is independent and can serve multiple
  resources. Sharing an identity also shares its effective access. [S5]

### Key Vault: managing the box is not reading its contents

- The **control plane** manages the vault resource. The **data plane** operates
  on keys, secrets, and certificates. A management role is not automatically
  permission to retrieve secret values. [S6]
- Under Azure role-based access control (RBAC), select data permissions for the
  needed object operation. Confirm the vault permission model; legacy access
  policies and RBAC are not interchangeable instructions. **Key Vault Purge
  Operator** purges deleted vaults, not individual keys, secrets, or
  certificates. [S6]
- Deploy and configure the vault, authorize the caller, and restrict network
  access. A firewall rule cannot grant secret-read permission; a data role
  cannot create a missing network path.
- Manage keys, secrets, and certificates as different object types. Plan their
  lifecycle rather than treating a stored credential as permanent.
- Secret scanning with Defender Cloud Security Posture Management (Defender
  CSPM) finds exposure; Defender for Key Vault provides workload protection.
  Finding an exposed credential is not the same as rotating it. [S1, S10]

### Governance: permission, configuration, and protection

- **Azure RBAC:** who can perform an operation at a scope? Check role actions
  and data actions, assignment scope, and excessive permissions. A broader
  scope cannot add an operation missing from a role definition. Manage Azure
  and Microsoft Entra custom roles in their respective authorization systems.
- **Azure Policy:** does the resource or action satisfy an organizational rule?
  Use built-in definitions first when they fit; create custom definitions for
  the actual gap. Auditing detects; enforcement/remediation depends on the
  chosen effect and configuration. An assessment is not automatic repair. [S7]
- **Resource locks:** guard management operations; do not treat them as a
  universal data-access control. **Azure Backup:** soft delete supplies a
  recovery window; immutability protects retained recovery points; Multi-User
  Authorization (MUA) with Resource Guard separates authorization of protected
  changes. Check irreversible settings before locking them. **Infrastructure
  as code:** deploy controls repeatably and verify them. [S1, S8, S17]
- In Defender for Cloud, evaluate regulatory compliance, select security
  standards, and remediate recommendations. A compliance view is evidence
  about assessed controls, not proof that every organizational obligation is met.

## D2 - Secure storage, databases, and networking (25-30%)

### Root question: where does the request travel, and who may use the data?

```text
Name resolution -> destination address -> route -> traffic filtering
                -> service endpoint/network configuration -> data authorization
```

Use this as a troubleshooting checklist, not a universal enforcement sequence.
Record the failing operation before changing anything.

### Storage and databases

- For Azure Storage, configure security settings, firewall rules, and data
  authorization independently. Allowed network sources still require valid
  authorization. Check the specific storage service; Azure Files has additional
  networking considerations. [S9]
- A **stored access policy** can constrain/revoke a service shared access
  signature (SAS), not an account or user-delegation SAS. Malware scan results
  require a response or downstream processing gate; an upload is not
  automatically held until clean. [S28, S29]
- For Azure SQL, separate **platform-level security**, **database auditing**,
  and **Defender for Databases**. A firewall rule cannot generate the audit trail
  that was never configured, and auditing does not itself block every attack.
- Configure auditing for the correct target: Azure SQL Database or Azure SQL
  Managed Instance. Verify the destination and actual event arrival. Enable the
  Defender protection appropriate to the Azure database service. [S1]
- Match audit destinations to their jobs: Blob Storage for a protected archive,
  Log Analytics for operational queries, and Event Hubs for event streaming.
  Database auditing and Managed Instance server audits have different setup
  paths; configure destination access, networking, delivery, and retention.
  [S20, S24]
- **SQL data boundaries:** Transparent Data Encryption (TDE) protects files at
  rest; Always Encrypted protects selected columns at the client. Row-level
  security filters rows; dynamic masking changes returned values, not stored
  data. Privileged readers or UNMASK permission can bypass masking. [S23]

### Select a network control by the boundary it enforces

- **Network security groups (NSGs)** filter traffic; **application security
  groups (ASGs)** let rules refer to workload groups. Do not mistake a grouping
  object for an independently enforced firewall. [S12]
- **Azure Virtual Network Manager** centralizes network management and security
  policy. **Azure Virtual WAN** concerns managed wide-area connectivity.
  **Virtual private network (VPN)** security concerns the connection itself.
  Pick the boundary specified by the scenario, not the broadest product name.
- **Microsoft Entra Private Access** addresses identity-centric access to private
  resources. Do not assume it is synonymous with Azure Private Link.
- A **private endpoint** is a consumer-side network interface with a private
  address connecting to a Private Link resource. A **Private Link service**
  publishes a service for private consumption. The two sides are not
  interchangeable. Check approval, target subresource, and name resolution. [S11]
- A private endpoint is not, by itself, proof that public access is disabled.
  Verify the target service's public-network settings separately. For Storage,
  blob and file access require their respective private endpoints and DNS. [S11]
- **Azure Firewall** supplies centralized traffic inspection/filtering.
  **Azure Network Watcher** diagnoses the effective rules and traffic path.
  A diagnostic result explains a configuration; it does not replace one.

### A common two-layer failure

An application has the right data role but cannot read storage. Adding a
broader role does not repair an incorrect address, missing route, or disallowed
network source. Conversely, successful connectivity does not authorize the
read. Change the failing gate, then retry the exact operation.

## D3 - Secure compute (20-25%)

### Root question: what can the workload see, do, and expose?

AI security is explicitly part of this domain. Do not reduce compute revision
to virtual machines and containers. The current guide includes all of these
layers; the [AI security learning path][S13] explains their relationship.

- **Data exposure:** identify SharePoint overexposure; use Microsoft Purview
  Data Security Posture Management (DSPM) to identify Microsoft Copilot and AI
  application data risks. Narrow inappropriate data access at its source.
- **Identity:** apply supported Conditional Access controls to Microsoft Entra
  Agent ID, manage agent access, and analyze agent-identity blast radius with
  Microsoft Defender XDR. Ask which resources a compromised identity can reach.
- **Runtime:** enable and configure real-time protection for Microsoft Copilot
  Studio agents. This is a separate task from reducing data permissions.
- **Model traffic:** configure and deploy AI Gateway in Azure API Management
  for Microsoft Foundry. Identify callers, apply consumption policies, log
  requests, and restrict backend bypass. A gateway cannot govern traffic
  that bypasses it. [S21]
- **Guardrails and protection:** configure Foundry agent guardrails, enable
  Defender for AI Service in Defender for Cloud workload protection, and monitor
  its Data and AI security dashboard. Guardrails are not replacements for
  authorization. Manage agents in the Microsoft 365 admin center. [S1, S13]

### Servers: separate entry path, exposure time, and host protection

- **Disk encryption** protects stored disk data; it does not decide which
  authenticated application may retrieve a record.
- **Azure Bastion** provides a managed administrative connection path;
  **just-in-time (JIT) VM access** limits when management ports are exposed.
  Neither is a replacement for the operating system's authorization.
- **Azure Arc** extends management/security controls to hybrid and multicloud
  servers. Onboard those servers to Defender for Servers; merely connecting
  infrastructure does not prove every workload-protection feature is enabled.
- Configure Defender for Servers vulnerability scanning and **endpoint
  detection and response (EDR)**. Agent-based scanning requires Servers P1/P2;
  agentless requires P2 or Defender CSPM, plus supported/configured machines
  not excluded from scanning. Agentless is not runtime EDR. [S25]
- Configure VM security type, secure boot, **virtual Trusted Platform Module
  (vTPM)**, and integrity monitoring: validate the signed boot chain, record
  measurements, and expose attestation failures. These are not application
  permissions or a promise of confidential memory protection. [S18]
- Use **Azure Machine Configuration** to enforce the intended server security
  configuration. Verify actual compliance rather than only deployment success.
  [S1, S10]

### Application platforms: put each control on the resource it protects

- **Containers:** use Defender for Containers for misconfiguration/runtime
  risks. Configure controls for Azure Kubernetes Service (AKS), Azure Container
  Registry, Azure Container Instances, and Azure Container Apps individually.
  Registry protection is not identical to protection of running containers.
- **Functions:** check both authentication and network access. Apply the
  corresponding security controls to Logic Apps and App Service.
- **Azure Web Application Firewall:** protect the web application boundary.
  **API Management policies:** protect back-end application programming
  interfaces (APIs). Do not use a model guardrail as a substitute for either.
  [S1]

**Changing-feature caution:** the current Conditional Access overview labels
agent targeting preview. Confirm the exact agent feature, licensing, regional
availability, and current documentation before relying on it. Inclusion in the
exam outline does not make every related capability generally available. [S3]

## D4 - Manage and monitor security posture (20-25%)

### Root question: do we need assessment, detection, evidence, or action?

```text
Assess exposure -> prioritize/remediate configuration
Protect workload -> detect suspicious activity
Collect events -> investigate -> coordinate response -> execute action
```

These functions cooperate; no single dashboard proves the whole chain works.

### Defender for Cloud and external exposure

- **Defender CSPM** identifies posture risks. Evaluate compliance against
  security frameworks and prioritize remediation. **Cloud workload protection**
  plans defend specific workload types; verify that the right plans are
  enabled and configured. Posture assessment is not identical to runtime
  protection. [S10]
- Connect hybrid environments, Amazon Web Services (AWS), and Google Cloud
  Platform (GCP) where required. Validate connector permissions and observed
  coverage; registration alone is not evidence that every resource is protected.
- Configure **Microsoft Defender Vulnerability Management** settings for
  Azure VMs. Use **Microsoft Defender External Attack Surface Management
  (EASM)** to discover unprotected assets and vulnerabilities in the external
  attack surface. Do not confuse internal inventory with external discovery.
  [S1]

### Microsoft Sentinel: verify each link in the telemetry chain

1. **Workspace and roles:** create/connect the workspace and assign the correct
   permissions. Permission to view data is not automatically permission to
   change content or execute response actions.
2. **Content:** install and use content hub solutions. Packaged content and a
   functioning data connection are separate prerequisites.
3. **Ingestion:** configure Microsoft connectors for Azure resources; implement
   syslog and **Common Event Format (CEF)** collection. For Windows Security
   events, configure data collection rules, including **Windows Event
   Forwarding (WEF)** where required.
   For CEF via **Azure Monitor Agent (AMA)**, distinguish the incoming syslog
   hop from forwarding to the workspace. Configure **Transport Layer Security
   (TLS)** on the source/daemon hop when required; secure onward transport
   does not secure that hop automatically. [S19]
4. **Storage:** create custom log tables for the ingested data and configure
   the data collection rule (DCR), schema, destination, and ingestion
   permissions. The Logs Ingestion API can use the DCR's ingestion endpoint;
   a separate data collection endpoint (DCE) is required for Private Link or
   when that endpoint is absent. Basic tables have a **30-day query period**;
   distinguish this from total retention and other table plans. [S26, S27]
5. **Automation:** automation rules evaluate triggers and conditions and can
   update incidents or call playbooks. For Sentinel connector playbooks, Azure
   Logic Apps runs the workflow. The Defender portal also supports generated
   code-based playbooks, which are not Logic Apps. Confirm the playbook family,
   invocation permission, and permission to act on targets. [S14, S15]
6. **Audit investigation:** query Microsoft Purview Audit in Defender XDR, as
   specified by the current outline. Do not silently substitute a different
   investigation surface. [S1]

### Microsoft Security Copilot

Configure workspaces, roles and permissions, plugins, and Microsoft and Security
Store agents. Ask separately: who may use the workspace, which source a plugin
can access, and what an enabled agent can do. Enabling an assistant does not
repair an unconfigured connector or authorize a missing response action. [S1]
Distinguish adding a private custom plugin from publishing it organization-wide;
the course exposes separate governance controls. [S16]

## Cross-domain decision locks

### Derive the answer instead of matching a product name

1. **Name the protected asset:** directory object, vault object, storage data,
   database, packet path, host, application, agent, or telemetry.
2. **Name the operation:** sign in, activate, read, modify, connect, assess,
   detect, collect, or respond.
3. **Name the gate:** identity policy, role permission, network path,
   service control, or workflow authorization.
4. **Find the smallest sufficient change:** the correct resource, operation,
   scope, and lifecycle. A broader permission is not a repair for a network fault.
5. **Prove it:** exercise the exact requested operation and verify the resulting
   evidence. Configuration presence and effective behavior are different facts.

### Why plausible distractors fail

- **Wrong plane:** managing a vault is not reading secrets from it.
- **Wrong boundary:** a firewall rule does not grant data permissions.
- **Wrong verb:** an audit detects; it does not necessarily block or remediate.
- **Wrong timing:** privileged-role activation and VM-port opening solve
  different just-in-time requirements.
- **Wrong layer:** a Foundry guardrail is not a database role or network rule.
- **Incomplete chain:** installed content is not a connected log source;
  an automation trigger is not proof the playbook can modify its target.
- **Wrong tie-breaker:** a broad administrator role might work but fails a
  least-privilege constraint when a narrower sufficient role is available.

### Last-pass scope sweep

- D1: Entra access, Key Vault, policy/compliance, roles/locks, backup, code.
- D2: storage, SQL/auditing, groups, managed networking, private access, firewall.
- D3: AI data/identity/runtime/gateway/guardrails, servers, container/app controls.
- D4: posture/protection, hybrid connectors, external exposure, Sentinel,
  Purview Audit, Security Copilot.

Do not infer readiness from having read this document. Use new scenarios and
hands-on validation; keep the full [blueprint](../../blueprint.json) as the
scope checklist.

## First-party sources and verification

Links below support the conceptual distinctions above. All checked 2026-12-07.
The outline is authoritative for exam scope, not a guarantee of feature
availability or a complete configuration procedure.

- **S1 - [SC-500 study guide][S1]:** complete published scope and domain weights.
- **S2 - [Privileged Identity Management][S2]:** time/approval-based activation.
- **S3 - [Conditional Access][S3]:** signals, policy decisions, agent preview note.
- **S4 - [Application and service principal objects][S4]:** identity object model.
- **S5 - [Managed identities][S5]:** tokens, identity lifecycles, authorization.
- **S6 - [Key Vault access planes and RBAC][S6]:** management versus object access.
- **S7 - [Azure Policy][S7]:** definitions, assignment, assessment and enforcement.
- **S8 - [Resource locks][S8]:** management-plane protection and limitations.
- **S9 - [Storage network security][S9]:** network rules plus authorization.
- **S10 - [Defender for Cloud][S10]:** posture and workload protection.
- **S11 - [Private endpoints][S11]:** consumer interface, approval, DNS, access.
- **S12 - [Network security groups][S12]:** traffic filtering and rule evaluation.
- **S13 - [Implement security for AI][S13]:** data, identity and runtime layers.
- **S14 - [Sentinel automation rules][S14]:** triggers, conditions and actions.
- **S15 - [Run Sentinel playbooks][S15]:** invocation and authorization.
- **S16 - [Official SC-500T00-A course][S16]:** course structure and exercises;
  [companion](../course/README.md) links individual summaries and checks and
  records course-versus-product cautions.
- **S17 - [Backup protection mechanisms][S17]:** soft delete and immutability;
  independent MUA authorization is explained in the linked companion.
- **S18 - [Trusted Launch components][S18]:** boot validation and measurements.
- **S19 - [CEF connector topology][S19]:** forwarder architecture and TLS hop.
- **S20 - [SQL audit destinations][S20]:** archive, query, and stream purposes.
- **S21 - [AI Gateway architecture][S21]:** caller controls, policy and logging.
- **S22 - [Authentication strengths][S22]:** passwordless versus phishing-resistant;
  mutually exclusive MFA/strength grant controls.
- **S23 - [Dynamic data masking][S23]:** result redaction, not encryption or denial.
- **S24 - [Managed Instance auditing][S24]:** instance-specific configuration.
- **S25 - [VM vulnerability scanning][S25]:** agent-based/agentless prerequisites.
- **S26 - [Log retention][S26]:** query periods versus long-term retention.
- **S27 - [Logs Ingestion API][S27]:** DCR and DCE endpoint requirements.
- **S28 - [Storage SAS][S28]:** stored-policy applicability and authorization.
- **S29 - [Defender for Storage][S29]:** scan results and response boundaries.

For service-specific configuration, follow the current links in
[exam.md](../../exam.md). Original summaries intentionally avoid volatile
pricing and portal click paths. The selected plan/query-period distinctions
above were rechecked during the atlas review; reverify them before deployment.
The [course cautions](../course/README.md#course-versus-product-cautions)
explain where current product documentation overrides course wording.

[S1]: https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/sc-500
[S2]: https://learn.microsoft.com/en-us/entra/id-governance/privileged-identity-management/pim-configure
[S3]: https://learn.microsoft.com/en-us/entra/identity/conditional-access/overview
[S4]: https://learn.microsoft.com/en-us/entra/identity-platform/app-objects-and-service-principals
[S5]: https://learn.microsoft.com/en-us/entra/identity/managed-identities-azure-resources/overview
[S6]: https://learn.microsoft.com/en-us/azure/key-vault/general/rbac-guide
[S7]: https://learn.microsoft.com/en-us/azure/governance/policy/overview
[S8]: https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/lock-resources
[S9]: https://learn.microsoft.com/en-us/azure/storage/common/storage-network-security
[S10]: https://learn.microsoft.com/en-us/azure/defender-for-cloud/defender-for-cloud-introduction
[S11]: https://learn.microsoft.com/en-us/azure/private-link/private-endpoint-overview
[S12]: https://learn.microsoft.com/en-us/azure/virtual-network/network-security-groups-overview
[S13]: https://learn.microsoft.com/en-us/training/paths/implement-ai-security/
[S14]: https://learn.microsoft.com/en-us/azure/sentinel/automate-incident-handling-with-automation-rules
[S15]: https://learn.microsoft.com/en-us/azure/sentinel/automation/run-playbooks
[S16]: https://learn.microsoft.com/en-us/training/courses/sc-500t00
[S17]: https://learn.microsoft.com/en-us/training/modules/protect-backup-data-azure-backup-security/2-enable-soft-delete-immutable-vaults
[S18]: https://learn.microsoft.com/en-us/training/modules/configure-trusted-launch-azure-virtual-machines/2-identify-trusted-launch-components
[S19]: https://learn.microsoft.com/en-us/training/modules/connect-common-event-format-logs-to-azure-sentinel/2-plan-for-common-event-format-cef-connector
[S20]: https://learn.microsoft.com/en-us/training/modules/configure-azure-sql-auditing/3-configure-audit-destinations
[S21]: https://learn.microsoft.com/en-us/training/modules/configure-ai-gateway-security-foundry/2-examine-ai-gateway-architecture
[S22]: https://learn.microsoft.com/en-us/entra/identity/authentication/concept-authentication-strengths
[S23]: https://learn.microsoft.com/en-us/azure/azure-sql/database/dynamic-data-masking-overview?view=azuresql
[S24]: https://learn.microsoft.com/en-us/azure/azure-sql/managed-instance/auditing-configure?view=azuresql
[S25]: https://learn.microsoft.com/en-us/azure/defender-for-cloud/deploy-vulnerability-assessment-defender-vulnerability-management
[S26]: https://learn.microsoft.com/en-us/azure/azure-monitor/logs/data-retention-configure
[S27]: https://learn.microsoft.com/en-us/azure/azure-monitor/logs/logs-ingestion-api-overview
[S28]: https://learn.microsoft.com/en-us/azure/storage/common/storage-sas-overview
[S29]: https://learn.microsoft.com/en-us/azure/defender-for-cloud/defender-for-storage-introduction
