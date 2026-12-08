# SC-500 Course Companion - Original Practice Rationales

Explanations for the [original questions](PRACTICE-QUESTIONS.md), not an
answer key to Microsoft's course assessments. Sources checked **2026-12-07**.
These explanations do not record a learner score or imply assessed coverage.

## Q1 - A: condition the interactive access request

- **A:** Conditional Access evaluates the target sign-in conditions and can
  require multifactor authentication without rewriting resource permissions.
- **B:** resource configuration auditing does not challenge the user's sign-in.
- **C:** recreating the same permissions does not add conditional authentication.
- **D:** a management lock does not evaluate the analyst's access context.

Source: [course authentication unit](https://learn.microsoft.com/en-us/training/modules/manage-implement-authentication-methods/3-configure-mfa).
Catalog focus: `d1-o02-s01`.

## Q2 - D: permission must include the secret-value operation

- **A:** Key Vault Contributor manages the resource, not secret contents.
- **B:** Key Vault Reader exposes metadata, not sensitive secret values.
- **C:** Secrets Officer includes modification capabilities the app does not need.
- **D:** Secrets User supplies secret-content read access under the role-based
  access control (RBAC) model.

Source: [current product role definitions](https://learn.microsoft.com/en-us/azure/key-vault/general/rbac-guide).
Catalog focus: `d1-o09-s01`, `d1-o18-s01`.
Do not infer that a role's name describes every metadata operation it permits.

## Q3 - B: protect the authority to perform a critical change

- **A:** control of both resources by the compromised account defeats separation.
- **B:** Multi-User Authorization (MUA) and independently governed Resource Guard access add a distinct
  authorization boundary for the protected operations.
- **C:** retention changes address recovery timing, not independent authorization.
- **D:** extra logs help investigation but do not add an approval boundary.

Source: [Resource Guard and backup authorization](https://learn.microsoft.com/en-us/training/modules/protect-backup-data-azure-backup-security/3-configure-multi-user-authorization-rbac).
Catalog focus: `d1-o21-s01`.
Verify the selected vault type, protected operations, and role configuration
before implementing; not every backup action is automatically protected.

## Q4 - C: a private endpoint targets the requested storage service

- **A:** renaming the blob endpoint does not change its service subresource.
- **B:** more authorization cannot create the absent private file-service path.
- **C:** the file endpoint and correct DNS provide the missing private path.
- **D:** a public-endpoint allow rule does not provide private connectivity
  while public access remains disabled.

Source: [storage private endpoints](https://learn.microsoft.com/en-us/training/modules/configure-network-security-azure-storage/5-implement-private-endpoints).
Catalog focus: `d2-o13-s01`.

## Q5 - B: combine destinations with different jobs

- **A:** workload threat protection is not a configured audit archive or query store.
- **B:** auditing to an appropriately protected blob destination supports
  archival needs; Log Analytics supplies operational queries. Verify that
  immutability and retention actually satisfy the requirements.
- **C:** a stream without the required downstream stores does not supply both.
- **D:** a management lock is not event collection or a protected audit archive.

Source: [SQL audit destinations](https://learn.microsoft.com/en-us/training/modules/configure-azure-sql-auditing/3-configure-audit-destinations).
Catalog focus: `d2-o06-s01`.

## Q6 - A: provide a private route and close the public one

- **A:** configure the correct private path and DNS, prove it works, then
  disable the public-network path explicitly.
- **B:** a service endpoint still accesses the public service endpoint.
- **C:** broader authorization changes who may act, not where the traffic goes.
- **D:** grouping interfaces does not create a service private endpoint.

Sources: [course networking summary](https://learn.microsoft.com/en-us/training/modules/eliminate-public-exposure-paas-private-link/7-summary)
and [product private endpoint behavior](https://learn.microsoft.com/en-us/azure/private-link/private-endpoint-overview).
Catalog focus: `d2-o13-s01`.

## Q7 - D: attribute and control requests on their actual path

- **A:** a display label is not enforced caller authentication or consumption control.
- **B:** a content guardrail does not identify callers, constrain their quotas,
  or eliminate a direct backend route.
- **C:** more capacity does not isolate consumers or make a shared key attributable.
- **D:** distinct authenticated callers, gateway policies, diagnostics, and
  backend restrictions address the combined requirements.

Source: [course AI Gateway architecture](https://learn.microsoft.com/en-us/training/modules/configure-ai-gateway-security-foundry/2-examine-ai-gateway-architecture).
Catalog focus: `d3-o07-s01`.
Actual policy/identity configuration depends on supported gateway and backend
capabilities; the question does not claim that defaults provide these controls.

## Q8 - C: validate, measure, and expose integrity results

- **A:** storage/recovery controls do not establish the requested boot chain.
- **B:** an administrative connection path does not measure boot components.
- **C:** Secure Boot validates the signed chain; the virtual Trusted Platform
  Module (vTPM) holds measurements;
  integrity monitoring exposes attestation failures.
- **D:** permissions, packet filtering, and API keys act on unrelated boundaries.

Source: [Trusted Launch components](https://learn.microsoft.com/en-us/training/modules/configure-trusted-launch-azure-virtual-machines/2-identify-trusted-launch-components).
Catalog focus: `d3-o19-s01` through `d3-o19-s04`.
The supported VM and generation constraints are explicit in the scenario.

## Q9 - A: a trusted token must also be intended for this application programming interface (API)

- **A:** checking issuer/signature and the correct audience, together with
  required claims, rejects a token meant for a different resource.
- **B:** a subscription key is a shared secret, not token audience validation.
- **C:** response formatting occurs at the wrong boundary for caller validation.
- **D:** consumption limits cannot determine the token's intended resource.

Source: [course token-policy explanation](https://learn.microsoft.com/en-us/training/modules/implement-application-interface-security-management/2-configure-authentication-authorization-policies).
Catalog focus: `d3-o29-s01`.

## Q10 - C: remediate the verified shared dependency

- **A:** reducing finding count is not the same as breaking the confirmed paths.
- **B:** hiding a path does not change a permission or resource relationship.
- **C:** removing the unnecessary shared permission breaks the specified
  dependency; revalidation checks both security and intended behavior.
- **D:** visibility alone leaves the exploitable access unchanged.

Source: [course choke-point explanation](https://learn.microsoft.com/en-us/training/modules/identify-security-risks-posture-management/4-identify-attack-paths-choke-points).
Catalog focus: `d4-o01-s01`.
The unit marks its product experience preview. The reasoning here uses the
scenario's already-confirmed paths, not a claim that a preview is universally
available or that a quiet dashboard proves safety.

## Q11 - D: encryption must cover the hop named in the requirement

- **A:** retention affects stored history, not the appliance's transport.
- **B:** a query cannot retroactively encrypt events on the wire.
- **C:** workspace permissions do not configure the source/daemon connection.
- **D:** configure Transport Layer Security (TLS) on both ends of that syslog hop; the forwarder's secure
  onward transport is a different connection.

Source: [CEF connector security considerations](https://learn.microsoft.com/en-us/training/modules/connect-common-event-format-logs-to-azure-sentinel/2-plan-for-common-event-format-cef-connector).
Catalog focus: `d4-o11-s02`.
Confirm supported daemon/source configuration rather than assuming installing
Azure Monitor Agent (AMA) automatically secures every incoming transport.

## Q12 - B: private use and shared publication are different scopes

- **A:** the proposed user setting prevents the requested contributor testing
  and does not satisfy the dependency described by the course.
- **B:** contributors can add private plugins, while shared publication stays
  owner-controlled.
- **C:** this unnecessarily grants contributors organization-wide publication.
- **D:** disabling private use contradicts the experimentation requirement.

Source: [course plugin-governance settings](https://learn.microsoft.com/en-us/training/modules/manage-plugins-agents-security-copilot/2-configure-plug-in-settings).
Catalog focus: `d4-o19-s01`.
This is the checked course model, not an assurance that portal labels and
governance scope will remain unchanged.
