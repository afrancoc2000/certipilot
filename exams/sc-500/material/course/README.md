# SC-500T00-A Course Companion

Original summaries and learning aids for the
[official SC-500T00-A course](https://learn.microsoft.com/en-us/training/courses/sc-500t00),
reviewed **2026-12-07**. The course currently lists 12 learning paths.
This companion maps all 12 to the existing exam catalog and samples one
module's summary and knowledge-check entry point per path. It is not a
transcript, a line-by-line explanation of every unit, or a record of course
completion. The source-image inventory separately traverses all unit pages.

The [exam study guide](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/sc-500)
defines exam scope. Course examples provide implementation detail, not new
exam objectives. Where course text and current product documentation differ,
use the product documentation for behavior and retain the discrepancy below.

## What is included

- [Objective-by-objective visual coverage](VISUAL-COVERAGE.html): original
  diagrams for every catalog objective, exact subskill mappings, and four
  HTML/PDF domain atlases: 87 objective cards and all 118 catalog subskills.
  This is coverage of study material, not evidence of learner understanding.
- [Complete course-unit navigation](COURSE-UNIT-INDEX.html) and
  [official image inventory](OFFICIAL-DIAGRAMS.html): all 412 unit pages checked,
  with 235 content-image references to 233 distinct image URLs. Every distinct
  image URL returned HTTP 200. This inventories published HTML image
  declarations, including diagrams and screenshots; it is not a pixel-by-pixel
  review or an inspection of private/dynamically loaded assessment questions.
- [Original mechanism maps](MECHANISM-MAPS.html), also
  [printable as one landscape PDF](MECHANISM-MAPS.pdf): a compact four-map
  overview, not the complete objective atlas.
- [Reusable SVG diagrams](diagrams/README.md): the four overview maps plus
  87 objective exports retaining the atlas mechanisms, subskill IDs, and
  source links. The condensed cheat sheets reflect the same reviewed boundaries.
- [Twelve original scenario questions](PRACTICE-QUESTIONS.md), with
  [separate per-option explanations](PRACTICE-RATIONALES.md).
- Official diagram, summary, and knowledge-check links below. Microsoft's
  images and assessment questions remain on Microsoft Learn; none are copied.
- The [exam-day cheat sheet](../cheat-sheets/EXAM-DAY-CHEAT-SHEET.md) and
  [domain one-pagers](../cheat-sheets/README.md) incorporate selected course detail.

## D1 - Identity, access, and governance

### 1. Identity: prove identity, then constrain its use

[Learning path](https://learn.microsoft.com/en-us/training/paths/secure-access-resources-entra/)
| Catalog: `d1-o01` through `d1-o06`.

Authentication methods establish identity; Conditional Access determines
required access conditions; Privileged Identity Management (PIM) limits when
eligible privileges become active. Application definitions, tenant-local
principals, consent, and managed identities remain distinct configuration work.
Do not turn a human interactive authentication pattern into an unsupported
automation requirement.

Read the [authentication summary](https://learn.microsoft.com/en-us/training/modules/manage-implement-authentication-methods/8-summary),
then use its [official module assessment](https://learn.microsoft.com/en-us/training/modules/manage-implement-authentication-methods/7-knowledge-check).
For a visual, inspect the course's
[authentication-method spectrum and identity-platform architecture](https://learn.microsoft.com/en-us/training/modules/manage-implement-authentication-methods/2-explore-authentication-methods),
as well as the
[Conditional Access flow](https://learn.microsoft.com/en-us/training/modules/manage-implement-authentication-methods/3-configure-mfa).
Use the [local authentication diagram](objective-atlas/d1-atlas.html#d1-o03)
and [conditional-access diagram](objective-atlas/d1-atlas.html#d1-o02) together.
Passwordless and phishing-resistant are different properties; see the caution
below before treating the course spectrum as a universal security ranking.
Original practice: Q1.

### 2. Key Vault: possession of the container is not access to its contents

[Learning path](https://learn.microsoft.com/en-us/training/paths/configure-key-vault-security/)
| Catalog: `d1-o07` through `d1-o13`.

Separate resource management from operations on keys, secrets, and certificates.
Configure access permissions and the network boundary independently. Lifecycle
controls, logging, secret discovery, and threat protection address different
failure modes; one successful secret read does not prove all are configured.

Read the [vault summary](https://learn.microsoft.com/en-us/training/modules/configure-secure-key-vault/6-summary)
and [official knowledge check](https://learn.microsoft.com/en-us/training/modules/configure-secure-key-vault/5-knowledge-check).
The [access-plane diagram](https://learn.microsoft.com/en-us/training/modules/configure-secure-key-vault/3-configure-access)
is helpful, but read the role and agent-access cautions below. Original practice: Q2.

### 3. Governance and recovery: restrict both destructive actions and their authorization

[Learning path](https://learn.microsoft.com/en-us/training/paths/security-governance-compliance/)
| Catalog: `d1-o14` through `d1-o22`.

Policy evaluates configuration; role-based access control (RBAC) authorizes
operations; locks constrain management changes. For backups, distinguish a
post-deletion recovery window from protection against premature deletion.
Multi-User Authorization (MUA) with Resource Guard adds independent authorization
for protected operations. Separation fails if the same compromised principal
already holds the necessary authorization on both resources.

The [backup protection unit](https://learn.microsoft.com/en-us/training/modules/protect-backup-data-azure-backup-security/2-enable-soft-delete-immutable-vaults)
distinguishes soft delete and immutability; the
[Resource Guard unit](https://learn.microsoft.com/en-us/training/modules/protect-backup-data-azure-backup-security/3-configure-multi-user-authorization-rbac)
explains separation of authority. Review the
[backup summary](https://learn.microsoft.com/en-us/training/modules/protect-backup-data-azure-backup-security/5-summary)
and [official knowledge check](https://learn.microsoft.com/en-us/training/modules/protect-backup-data-azure-backup-security/4-knowledge-check).
Do not lock an irreversible protection setting before checking supported
workloads, retention requirements, and the current product procedure.
Original practice: Q3.

## D2 - Storage, databases, and networking

### 4. Storage: a network path is necessary but does not confer data permission

[Learning path](https://learn.microsoft.com/en-us/training/paths/implement-azure-storage-security/)
| Catalog: `d2-o01` through `d2-o04`.

Public-endpoint network rules, service exceptions, private connectivity, and
data authorization solve different problems. A storage private endpoint targets
a service subresource: a blob endpoint does not also provide a file endpoint.
Verify name resolution from every client network before removing public access.

See the [private endpoint diagram and explanation](https://learn.microsoft.com/en-us/training/modules/configure-network-security-azure-storage/5-implement-private-endpoints),
[network-security summary](https://learn.microsoft.com/en-us/training/modules/configure-network-security-azure-storage/7-summary),
and [official knowledge check](https://learn.microsoft.com/en-us/training/modules/configure-network-security-azure-storage/6-knowledge-check).
Original practice: Q4.

### 5. SQL: decide what evidence must be queried, retained, or streamed

[Learning path](https://learn.microsoft.com/en-us/training/paths/implement-azure-sql-database-security/)
| Catalog: `d2-o05` through `d2-o07`.

Platform security and Defender protection do not replace auditing. An audit
destination serves a purpose: Blob Storage can hold a protected archive,
Log Analytics supports operational queries, and Event Hubs supplies a stream
to consumers. Configure retention and tamper protection deliberately; choosing
a destination alone does not satisfy every compliance obligation.

Inspect the [audit-routing diagram](https://learn.microsoft.com/en-us/training/modules/configure-azure-sql-auditing/3-configure-audit-destinations),
then the [auditing summary](https://learn.microsoft.com/en-us/training/modules/configure-azure-sql-auditing/7-summary)
and [official knowledge check](https://learn.microsoft.com/en-us/training/modules/configure-azure-sql-auditing/6-knowledge-check).
Validate the procedure for Azure SQL Database versus SQL Managed Instance.
Original practice: Q5.

### 6. Networking: private connectivity and closure of public access are separate changes

[Learning path](https://learn.microsoft.com/en-us/training/paths/implement-network-security-controls-azure/)
| Catalog: `d2-o08` through `d2-o16`.

Select the enforcement boundary first: segmentation, centralized inspection,
hybrid access, or private service access. A service endpoint still uses the
service's public endpoint. A private endpoint supplies a private-address path;
explicitly verify the public-network setting, endpoint approval, service
subresource, Domain Name System (DNS), and routing.

Read the [private-exposure summary](https://learn.microsoft.com/en-us/training/modules/eliminate-public-exposure-paas-private-link/7-summary)
and [official knowledge check](https://learn.microsoft.com/en-us/training/modules/eliminate-public-exposure-paas-private-link/6-knowledge-check).
Use the [current private endpoint documentation](https://learn.microsoft.com/en-us/azure/private-link/private-endpoint-overview)
for service-specific behavior. Original practice: Q6.

## D3 - Compute, including AI

### 7. AI: attribute every caller and put controls on its actual route

[Learning path](https://learn.microsoft.com/en-us/training/paths/implement-ai-security/)
| Catalog: `d3-o01` through `d3-o11`.

The course connects data exposure, agent identities, runtime protection,
gateway traffic, guardrails, and governance. At the gateway, separate
caller identification, consumption limits, backend authentication, and
diagnostic logging. A shared credential weakens per-caller attribution;
a bypass route avoids the gateway's controls entirely.

Inspect the [AI Gateway architecture diagram](https://learn.microsoft.com/en-us/training/modules/configure-ai-gateway-security-foundry/2-examine-ai-gateway-architecture),
[gateway summary](https://learn.microsoft.com/en-us/training/modules/configure-ai-gateway-security-foundry/6-summary),
and [official knowledge check](https://learn.microsoft.com/en-us/training/modules/configure-ai-gateway-security-foundry/5-knowledge-check).
Also keep Purview, Copilot Studio runtime protection, Agent ID, and agent
administration in the broader study plan. Original practice: Q7.

### 8. Servers: establish trust before relying on higher-level protection

[Learning path](https://learn.microsoft.com/en-us/training/paths/server-vm-security/)
| Catalog: `d3-o12` through `d3-o20`.

Secure Boot validates the signed boot chain; the virtual Trusted Platform
Module (vTPM) records measurements; integrity monitoring exposes attestation
results. These complement, rather than replace, disk encryption, administrative
access controls, endpoint detection, vulnerability scanning, and configuration
enforcement. Verify virtual machine (VM) generation and feature support before migration.

See the [Trusted Launch boot-chain diagram](https://learn.microsoft.com/en-us/training/modules/configure-trusted-launch-azure-virtual-machines/2-identify-trusted-launch-components),
[summary](https://learn.microsoft.com/en-us/training/modules/configure-trusted-launch-azure-virtual-machines/7-summary),
and [official knowledge check](https://learn.microsoft.com/en-us/training/modules/configure-trusted-launch-azure-virtual-machines/6-knowledge-check).
Original practice: Q8.

### 9. Applications: authenticate the caller and independently secure the backend

[Learning path](https://learn.microsoft.com/en-us/training/paths/secure-application-platform-services/)
| Catalog: `d3-o21` through `d3-o29`.

A subscription key proves possession of a shared secret, not a particular
application identity. Token validation must check the signature, intended
issuer, audience, and required claims. Apply the right policy to the intended API scope,
and protect the backend connection separately. Retain the course's container,
serverless, App Service, and Web Application Firewall topics as separate work.

Read [API authentication policies](https://learn.microsoft.com/en-us/training/modules/implement-application-interface-security-management/2-configure-authentication-authorization-policies),
the [API security summary](https://learn.microsoft.com/en-us/training/modules/implement-application-interface-security-management/7-summary),
and [official knowledge check](https://learn.microsoft.com/en-us/training/modules/implement-application-interface-security-management/6-knowledge-check).
Original practice: Q9.

## D4 - Security posture and monitoring

### 10. Posture: prioritize the connection between findings, not just their count

[Learning path](https://learn.microsoft.com/en-us/training/paths/manage-security-posture-defender-cloud/)
| Catalog: `d4-o01` through `d4-o06`.

An exposed entry point, exploitable workload, broad identity permission, and
sensitive target can form a chain. A shared choke point may offer more
remediation leverage than several isolated low-impact findings. Verify the
actual path and remaining access after a change; an empty visualization does
not prove absence of all risk.

See the [attack-path diagram](https://learn.microsoft.com/en-us/training/modules/identify-security-risks-posture-management/4-identify-attack-paths-choke-points),
[posture summary](https://learn.microsoft.com/en-us/training/modules/identify-security-risks-posture-management/7-summary),
and [official knowledge check](https://learn.microsoft.com/en-us/training/modules/identify-security-risks-posture-management/6-knowledge-check).
The sampled attack-path unit labels its experience preview; verify current
product availability and plan prerequisites before implementation.
Original practice: Q10.

### 11. Sentinel: secure every hop from appliance to response

[Learning path](https://learn.microsoft.com/en-us/training/paths/implement-activity-event-collection-sentinel/)
| Catalog: `d4-o07` through `d4-o16`.

For Common Event Format (CEF) via Azure Monitor Agent (AMA), distinguish
appliance-to-Linux-forwarder transport, the forwarder's syslog daemon,
AMA/data collection configuration, and workspace ingestion. Encrypting the
forwarder's onward connection does not automatically encrypt the first hop.
Configure Transport Layer Security (TLS) on the source/daemon connection when
the requirement calls for it, then verify actual events and response permissions.

The [CEF planning unit](https://learn.microsoft.com/en-us/training/modules/connect-common-event-format-logs-to-azure-sentinel/2-plan-for-common-event-format-cef-connector)
contains both Azure-hosted and external-forwarder diagrams. Review its
[summary/resources](https://learn.microsoft.com/en-us/training/modules/connect-common-event-format-logs-to-azure-sentinel/5-summary-resources)
and [official module assessment](https://learn.microsoft.com/en-us/training/modules/connect-common-event-format-logs-to-azure-sentinel/4-knowledge-check).
Original practice: Q11.

### 12. Security Copilot: distinguish private experimentation from publication

[Learning path](https://learn.microsoft.com/en-us/training/paths/deploy-operate-security-copilot/)
| Catalog: `d4-o17` through `d4-o20`.

Workspace authorization, adding a private plugin, publishing a shared plugin,
and enabling an agent are different governance decisions. Permit the smallest
necessary scope. Check the dependencies among current plugin settings rather
than assuming one broad contributor switch covers every requirement.

Inspect the [plugin-permission dependency diagram](https://learn.microsoft.com/en-us/training/modules/manage-plugins-agents-security-copilot/2-configure-plug-in-settings),
[plugin/agent summary](https://learn.microsoft.com/en-us/training/modules/manage-plugins-agents-security-copilot/7-summary),
and [official knowledge check](https://learn.microsoft.com/en-us/training/modules/manage-plugins-agents-security-copilot/6-knowledge-check).
Original practice: Q12.

## Course-versus-product cautions

Two differences were verified on 2026-12-07 in the course's
[Key Vault access unit](https://learn.microsoft.com/en-us/training/modules/configure-secure-key-vault/3-configure-access):

- **Purge target:** the course describes Key Vault Purge Operator in terms
  of vault objects. The [product RBAC guide](https://learn.microsoft.com/en-us/azure/key-vault/general/rbac-guide)
  defines that role for permanently deleting soft-deleted **vaults**. Do not
  substitute it for permission to purge individual secrets, keys, or certificates.
- **Agent eligibility:** the course rules out eligible PIM assignments for
  agent identities categorically. The newer
  [PIM product overview](https://learn.microsoft.com/en-us/entra/id-governance/privileged-identity-management/pim-configure)
  lists eligible Azure resource roles for agents/agent identities among its
  **preview** capabilities. Do not teach either universal unavailability or
  universal support: verify the exact provider, identity type, feature status,
  licensing, and activation mechanism.

**Authentication-spectrum caution:** the
[authentication-methods unit](https://learn.microsoft.com/en-us/training/modules/manage-implement-authentication-methods/2-explore-authentication-methods)
suggests managed-device enforcement can give Authenticator passwordless
phone sign-in the same phishing resistance as origin-bound methods.
The [product authentication-strength definitions](https://learn.microsoft.com/en-us/entra/identity/authentication/concept-authentication-strengths)
distinguish passwordless multifactor authentication from phishing-resistant
multifactor authentication: Authenticator phone sign-in is in the former,
not the latter. Device restrictions are additional controls, not a change to
that protocol property. Authenticator passkeys are a different method from
Authenticator push or phone sign-in. These claims were checked on 2026-12-07.

**Agentless-scanning entitlement:** the
[VM scanning unit](https://learn.microsoft.com/en-us/training/modules/configure-defender-vulnerability-management/3-configure-vulnerability-scanning-azure-vms)
describes an integrated/hybrid option under Plan 1 or Plan 2 without separating
agentless eligibility. The
[product prerequisites](https://learn.microsoft.com/en-us/azure/defender-for-cloud/deploy-vulnerability-assessment-defender-vulnerability-management)
distinguish agent-based scanning under Defender for Servers P1/P2 from
agentless scanning under P2 or Defender CSPM. Check machine support, enablement,
and [exclusion tags](https://learn.microsoft.com/en-us/azure/defender-for-cloud/exclude-machines-agentless-scanning);
a subscription setting does not prove that every VM was assessed.

**Basic log query period:** the
[course retention unit](https://learn.microsoft.com/en-us/training/modules/manage-data-storage-audit-logs-sentinel/3-implement-data-retention/)
uses eight days for Basic interactive retention. The
[current product documentation](https://learn.microsoft.com/en-us/azure/azure-monitor/logs/data-retention-configure)
specifies a fixed 30-day query period. Keep table plan, query window, and
long-term retention separate rather than memorizing the older course number.

**Ingestion endpoint:** the
[custom-table unit](https://learn.microsoft.com/en-us/training/modules/manage-data-storage-audit-logs-sentinel/2-create-custom-log-tables/)
requires a separate data collection endpoint (DCE). The
[Logs Ingestion API documentation](https://learn.microsoft.com/en-us/azure/azure-monitor/logs/logs-ingestion-api-overview)
also supports the ingestion endpoint on a data collection rule (DCR). A DCE is
required for Private Link or when the DCR lacks that endpoint, not for every
deployment. These additional differences were checked on 2026-12-07.

Do not memorize scenario-specific numbers, portal paths, or irreversible
settings from a course example as universal defaults. The presence of a summary,
diagram, or completed badge is not evidence that a control works in your tenant.

## How to use this companion

For each path: read the mechanism summary, inspect the official diagram where
linked, explain the original map in your own words, and attempt the matching
original question before opening its rationale. Use official knowledge checks
on Microsoft Learn; sign-in or assessment UI requirements may apply.

The module assessment landing pages were checked, but no assessment was
submitted and no official questions or solutions were imported. Reading these
files does not record attempts, study completion, or progress. A tracked study
session must still collect genuine answers through the normal workflow.

The original SVG diagrams live in [diagrams/](diagrams/). To reprint
[MECHANISM-MAPS.html](MECHANISM-MAPS.html), use A4 landscape, 100% scale,
background graphics on, browser headers/footers off, and the stylesheet's margins.

The [full objective atlases](VISUAL-COVERAGE.html) have HTML sources and
validated landscape PDFs: D1 has six pages, D2 four, D3 eight, and D4 five.
All source text is preserved, and print geometry and clipping were checked.
For manual regeneration, use the same print settings and print every page.
Edit their HTML sources and retain each objective's
root question, actual diagram, subskill mapping, failure boundary, and verified
sources. Keep the
[coverage mapping](visual-coverage.json) aligned with the catalog revision.
The [machine-readable source scan](official-course-images.json) records every
unit and its declared content-image URLs. Neither the source inventory nor a
complete local diagram mapping means that every implementation detail has
been explained or that private assessment content was reviewed.
