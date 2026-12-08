# SC-500 Course Companion - Original Practice

Twelve original single-answer scenarios, one for each course learning path.
They are not Microsoft Learn knowledge-check questions, exam questions, or
a weighted mock. No score, timing, or learning evidence is recorded by opening
this file. Official assessment links are in the [course companion](README.md).

For each question, select one option and explain the mechanism plus one
distractor's failure. Consult [rationales](PRACTICE-RATIONALES.md) only afterward.
Product/source checks: **2026-12-07**.

## Q1 - Identity access conditions

A team has already assigned analysts the correct resource role. For interactive
access to a sensitive application, security requires additional authentication
when analysts sign in from outside approved locations. Their resource
permissions must not change. What should the team configure?

- A. A Conditional Access policy targeting the application and relevant sign-ins.
- B. An Azure Policy assignment auditing the application's resource properties.
- C. A custom Azure role containing the analysts' existing resource permissions.
- D. A resource lock protecting the application's management configuration.

## Q2 - Key Vault least privilege

An application's managed identity can reach a key vault using role-based
access control (RBAC) and obtain a valid token. It must retrieve a secret value, but must not create
or update secrets. Which built-in role is the best fit at the required scope?

- A. Key Vault Contributor.
- B. Key Vault Reader.
- C. Key Vault Secrets Officer.
- D. Key Vault Secrets User.

## Q3 - Independent backup authorization

A security team wants a stolen backup-operator account to be insufficient,
by itself, to authorize designated high-impact backup changes. Recovery windows
and data-retention controls are already addressed. Which design adds the
missing separation of authority?

- A. Give the backup operator ownership of the vault and its Resource Guard.
- B. Configure Multi-User Authorization with independently controlled Resource Guard access.
- C. Increase the operator's backup data retention period without changing authorization.
- D. Send backup activity logs to an additional monitoring workspace.

## Q4 - Storage subresources

A client privately accesses Blob Storage successfully. The same client must
now access Azure Files in the same storage account. Public access is disabled.
Identity authorization is correct, but no file-service private endpoint exists.
What additional configuration is needed?

- A. Give the blob endpoint a second name for the file service.
- B. Add another client data role while keeping the endpoint unchanged.
- C. Create a file-service private endpoint and configure its name resolution.
- D. Add a public-IP allow rule while keeping public network access disabled.

## Q5 - SQL audit destinations

A database team needs both a tamper-resistant Azure SQL Database audit archive
and operational queries over recent audit events. Which design directly
addresses both purposes?

- A. Enable database threat detection without configuring an audit destination.
- B. Configure auditing to Blob Storage with immutable retention and to Log Analytics.
- C. Configure only an Event Hubs stream with no archive or query destination.
- D. Extend a resource lock on the database without enabling event collection.

## Q6 - Eliminate public service access

A service endpoint and storage firewall rules currently allow a selected subnet
to use a storage account's public endpoint. The new requirement prohibits public
network access while retaining private access for that workload. What should
the team do?

- A. Configure the private endpoint and Domain Name System (DNS) resolution, validate them, then disable public access.
- B. Retain the service endpoint and add more public-IP firewall restrictions.
- C. Assign a data role at subscription scope while leaving networking unchanged.
- D. Deploy an application security group (ASG) for clients without changing the storage endpoint configuration.

## Q7 - AI caller attribution and consumption

Three background applications share one model application programming interface
(API) key. The team needs
per-application attribution and consumption controls on model requests.
The backend must not remain a usable gateway-bypass route. Which design best
meets the requirement?

- A. Keep direct calls and attach a different display name to each application.
- B. Keep the shared key and configure only a model response guardrail.
- C. Grant a larger model quota without changing the request path or identity.
- D. Route calls through AI Gateway with distinct identities, limits, logging, and backend restrictions.

## Q8 - Boot integrity

A supported Generation 2 virtual machine requires signed boot verification,
boot measurements, and visibility of attestation failures. The requirement
does not call for protection of data in use through confidential computing.
Which set directly addresses the requested boot-integrity capabilities?

- A. Disk encryption, a longer backup retention period, and a resource lock.
- B. Bastion connectivity, just-in-time port access, and a private endpoint.
- C. Secure Boot, a virtual Trusted Platform Module, and integrity monitoring.
- D. A data-reader role, a network security group, and an API subscription key.

## Q9 - Token audience

An API accepts valid subscription keys. Security now also requires tokens
issued by an approved authority and intended specifically for this API.
An attacker must not reuse a token issued for a different application.
Which control addresses the missing requirement?

- A. Inbound token validation covering signature, issuer, audience, and required claims.
- B. A longer subscription-key lifetime with no change to token validation.
- C. An outbound response-header policy with no caller validation.
- D. A larger rate limit with no change to the authentication policy.

## Q10 - Remediation leverage

Investigation confirms that three exploitable paths to sensitive data all
depend on the same unnecessary identity permission. The workload owner verifies
that removing that permission will preserve required operations. Which action
most directly breaks the shared link in those confirmed paths?

- A. Close three unrelated informational recommendations to reduce finding count.
- B. Change the visualization's filters so that the paths are no longer displayed.
- C. Remove the unnecessary permission and revalidate the paths and workload.
- D. Add another dashboard without changing the exposed access relationship.

## Q11 - CEF transport

A network appliance sends Common Event Format (CEF) records to a Linux
forwarder over unencrypted syslog. Azure Monitor Agent (AMA) securely forwards
the collected events onward. Policy requires encryption on the
appliance-to-forwarder connection too. What must be changed?

- A. Increase workspace retention without changing the source connection.
- B. Add another analytics query without changing the syslog daemon.
- C. Grant additional workspace-reader permissions to the appliance.
- D. Configure Transport Layer Security on the appliance and forwarder's syslog connection.

## Q12 - Plugin publication governance

Security Copilot contributors may test custom plugins in their own sessions,
but only owners may publish custom plugins organization-wide. Under the
course's current plugin-governance model, which settings meet that requirement?

- A. Owners only for user-scope plugins; owners and contributors for organization scope.
- B. Owners and contributors for user scope; owners only for organization scope.
- C. Owners and contributors for both user scope and organization scope.
- D. Disable private custom plugins and allow organization-wide publication.
