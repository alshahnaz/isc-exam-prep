# ISC practice review: Yes/No scenarios

Study notes from a 99-question practice run (score: 87/99), plus two matching items. Questions are reworded in my own words, in the ISC exam's **DOMC-style Yes/No format**. Answers were checked against SailPoint documentation where possible.

**How to use:** read the scenario, decide **Yes** or **No**, then open "Answer" to check.

**Notes on answer keys**
- ⚠️ **Disputed:** the practice bank's key disagrees with SailPoint docs. The answer shown here follows the docs.
- ❓ **Unverified:** no SailPoint doc found either way. The bank's key is shown.

**Tip:** absolute words ("always", "only", "every", "fully", "regardless", "guarantees") were almost always **No**.

---

### 1. Configuration Hub restore
A bad change was deployed. Valid step: create a draft from an earlier backup, review/adjust it, then deploy it.
<details><summary>Answer</summary>

**Yes.** Restore flow is Backup → Draft → Review/Edit → Deploy. Note: a draft can only remove or modify objects that are in the backup; it can't add new ones.
</details>

### 2. Configuration Hub purpose
Configuration Hub can keep prod and sandbox configuration consistent and back up/restore configuration.
<details><summary>Answer</summary>

**Yes.** Backups, drafts, cross-tenant migration and object mappings. It moves configuration only, not identities or accounts.
</details>

### 3. AD over TLS fails with "PKIX path validation failed"
Fix: upload the certificate on the AD source's TLS Settings page. ⚠️
<details><summary>Answer</summary>

**No.** The AD source has only a "Use TLS" checkbox. The certificate and its chain go on the **VA** (`/home/sailpoint/certificates`).
</details>

### 4. Certification evidence
Reviewer decisions made before sign-off are final audit evidence.
<details><summary>Answer</summary>

**No.** Decisions lock and remediation starts only at **sign-off**.
</details>

### 5. Temporary elevated access
Requiring a business purpose, an accountable approval and an end date is a sound control.
<details><summary>Answer</summary>

**Yes.** Request comment + approval scheme + access end date (least privilege, time-bound).
</details>

### 6. Non-authoritative source aggregation
It always creates identities for accounts that don't correlate.
<details><summary>Answer</summary>

**No.** Only authoritative sources (linked to an identity profile) create identities. Others correlate or stay uncorrelated.
</details>

### 7. Attribute Sync location
Attribute Sync is configured on the source to push identity attribute changes to account attributes.
<details><summary>Answer</summary>

**Yes.** Source → Account Management → Attribute Sync.
</details>

### 8. Role descriptions
A clear business description on a role helps reviewers make better decisions.
<details><summary>Answer</summary>

**Yes.** Names, descriptions and owners all improve reviewer context.
</details>

### 9. Search operator precedence
To find active identities in Finance or Legal, group the OR in parentheses before the AND.
<details><summary>Answer</summary>

**Yes.** `(attributes.department:Finance OR attributes.department:Legal) AND attributes.cloudLifecycleState:active`. AND binds tighter than OR.
</details>

### 10. Manager campaign prerequisites
Validate manager correlation before launching a manager certification.
<details><summary>Answer</summary>

**Yes.** SailPoint says to confirm every identity has a manager first. Identities without a manager aren't included in a manager campaign.
</details>

### 11. VA network
The VA needs network access to the source and outbound HTTPS to the SailPoint cloud.
<details><summary>Answer</summary>

**Yes.** No inbound ports are needed.
</details>

### 12. Mover with a criteria-based role
When HR changes a user's department, access from the old department's criteria-based role is removed.
<details><summary>Answer</summary>

**Yes.** Identity processing re-evaluates role criteria. Requested access is not removed this way.
</details>

### 13. SoD case closed without changing access
Closing the investigation administratively proves the conflict is gone.
<details><summary>Answer</summary>

**No.** A documented decision isn't a technical change. The conflicting access is still there.
</details>

### 14. Custom HR-like app as authoritative source
A generic connector (Delimited File, JDBC, Web Services) can make it authoritative.
<details><summary>Answer</summary>

**Yes.** Link the source to an identity profile.
</details>

### 15. Segments
Segment membership grants access to the items in the segment.
<details><summary>Answer</summary>

**No.** Segments control **visibility** in the Request Center only.
</details>

### 16. Review reassigned to an admin
A user with no manager from HR is a valid reason a review lands with an admin.
<details><summary>Answer</summary>

**Yes.** In search campaigns with Manager as reviewer, items with no manager go to the campaign creator. Self-review prevention also reassigns items.
</details>

### 17. Failed access request
Checking the activity details tells you whether it failed at approval or at the connector.
<details><summary>Answer</summary>

**Yes.** Pending/rejected approval vs a target error after approval.
</details>

### 18. Governance group approval
A majority of members must approve.
<details><summary>Answer</summary>

**No.** All members are notified, and any one member decides for the group.
</details>

### 19. Range syntax
`accountCount:[1 to 4` finds identities with 1–4 accounts.
<details><summary>Answer</summary>

**No.** Missing `]` and lowercase `to`. Correct: `accountCount:[1 TO 4]`.
</details>

### 20. Entitlement metadata
A clear display name and description on an entitlement helps requesters and reviewers.
<details><summary>Answer</summary>

**Yes.**
</details>

### 21. Nested access query
`created:[now-24h TO now] AND (@access(displayName:New_Hire_Access) OR @access(source.name:Acme_HRMS))` finds identities created in the last day with that access or any access from that source.
<details><summary>Answer</summary>

**Yes.**
</details>

### 22. Roles across applications
A role can combine access from several sources.
<details><summary>Answer</summary>

**Yes.** An access profile is one source only. A role can span many.
</details>

### 23. Reading accounts into ISC
Provisioning reads accounts and memberships from the source.
<details><summary>Answer</summary>

**No.** That's **aggregation** (source → ISC). Provisioning writes (ISC → source).
</details>

### 24. SoD evaluation
Holding at least one entitlement from each policy list is evaluated as a potential violation.
<details><summary>Answer</summary>

**Yes.** One from each list is enough. Detection doesn't auto-revoke.
</details>

### 25. License role design
A Finance role that gives E3 meets all three requirements (no default license for contractors, E3 for Finance, max one license type).
<details><summary>Answer</summary>

**No.** It ignores contractors and lets Finance users keep the default license too. Check every requirement.
</details>

### 26. Least privilege
Users get only the access their approved duties need.
<details><summary>Answer</summary>

**Yes.**
</details>

### 27. Approved but rejected by target
An approved request whose provisioning the target rejected counts as access granted.
<details><summary>Answer</summary>

**No.** Evidence is completed provisioning confirmed by aggregation.
</details>

### 28. Empty governance group
Requests that need approval from an empty governance group can't be approved by anyone.
<details><summary>Answer</summary>

**Yes.** Keep at least two members.
</details>

### 29. Scheduled search content
The tab selected when saving a search affects what the scheduled report contains. ❓
<details><summary>Answer</summary>

**Yes** (bank key). Saved searches keep their columns; the tab detail wasn't confirmed in docs.
</details>

### 30. Nested query result type
A nested `@` condition in an identity search returns access profiles.
<details><summary>Answer</summary>

**No.** It filters identities and still returns identities.
</details>

### 31. What a source is
A source represents an external system with accounts or records (app, database, directory, HR).
<details><summary>Answer</summary>

**Yes.**
</details>

### 32. VA with outbound blocked
The VA still works because the admin can sign in to the tenant.
<details><summary>Answer</summary>

**No.** Only the VA's own outbound connectivity matters.
</details>

### 33. Overriding a closed request
An admin can reverse a denied or cancelled request.
<details><summary>Answer</summary>

**No.** Final decisions stay final. Submit a new request.
</details>

### 34. Denial comments
Comments can be required when an approver denies a request.
<details><summary>Answer</summary>

**Yes.** Configured with the access request settings for the role or access profile.
</details>

### 35. Orphan accounts
Investigate before deleting uncorrelated accounts.
<details><summary>Answer</summary>

**Yes.** They may be service accounts or correlation failures.
</details>

### 36. Correlating on full name
Correlating on display name reliably matches accounts when two people share a name.
<details><summary>Answer</summary>

**No.** Use a unique, stable attribute such as employee ID.
</details>

### 37. Missing new entitlement
Running an identity refresh pulls new entitlements from the source.
<details><summary>Answer</summary>

**No.** Only **entitlement aggregation** brings them in.
</details>

### 38. Correlation changes
Test new correlation logic before broad use.
<details><summary>Answer</summary>

**Yes.** Sandbox first, then sample checks.
</details>

### 39. VA for every source
Every source needs a customer-hosted VA.
<details><summary>Answer</summary>

**No.** SaaS/cloud-direct connectors and file sources don't.
</details>

### 40. Password change after denial
Changing the user's password turns a denied request into an approval.
<details><summary>Answer</summary>

**No.** Unrelated features.
</details>

### 41. Aggregation returns zero accounts
Review configuration and errors before treating the result as real.
<details><summary>Answer</summary>

**Yes.** The account delete threshold skips mass deletions and raises a warning.
</details>

### 42. Curly-brace range
`{1 TO 4}` is an inclusive range.
<details><summary>Answer</summary>

**No.** `[ ]` includes the ends; `{ }` excludes them.
</details>

### 43. Null attribute sync
A null identity attribute is never pushed to accounts.
<details><summary>Answer</summary>

**No.** Attribute sync propagates nulls. Use fallback transforms.
</details>

### 44. Approval reminders
Global reminder settings send governance group approvals only to the manager of an active member.
<details><summary>Answer</summary>

**No.** Members get it; escalation goes to the next level or the fallback approver.
</details>

### 45. User levels
An identity can be both Role Admin and Source Sub-Admin. ⚠️
<details><summary>Answer</summary>

**No.** SailPoint lists Role Admin + Source Sub-Admin as a pair that can't be assigned together (also Role Sub-Admin + Source Admin, Role Sub-Admin + Role Admin, Source Sub-Admin + Source Admin, Source Admin + Source Configuration Assignee).
</details>

### 46. Nested groups
Every connector handles nested group membership identically, so no need to check connector docs.
<details><summary>Answer</summary>

**No.** Behaviour varies by connector, version and schema settings.
</details>

### 47. Correlation with different display names
Correlating on a stable, consistently populated employee ID links accounts whose display names differ.
<details><summary>Answer</summary>

**Yes.** Correlation values should be unique.
</details>

### 48. Request and approve the same change
An SoD policy is appropriate when one person can request and approve a major change.
<details><summary>Answer</summary>

**Yes.** No one person should complete a whole transaction.
</details>

### 49. VA storage
The VA stores entitlements for indexing and search.
<details><summary>Answer</summary>

**No.** The VA connects and does work; data is stored and searched in the tenant.
</details>

### 50. Match the term
| Scenario | Answer |
|---|---|
| Admins with elevated rights on critical servers, unique creds + MFA | Privileged Access |
| Agent views medical history and SSN for a billing question | PII |
| Payroll admin can enter and approve payroll | Separation of Duties |

### 51. Order the steps: monthly distribution list audit
<details><summary>Answer</summary>

1. Gather data from the requestor to build the query
2. Run the query
3. Save and name the search
4. Schedule the saved search monthly
</details>

### 52. Access profile across sources
A standard access profile is meant to combine entitlements from multiple sources.
<details><summary>Answer</summary>

**No.** One source per access profile; use a role to combine.
</details>

### 53. Department from HR
Renaming an unrelated access profile updates the identity's department.
<details><summary>Answer</summary>

**No.** Department comes from the identity profile mapping.
</details>

### 54. Normalising values
A transform in the identity mapping can normalise "FIN" and "Finance".
<details><summary>Answer</summary>

**Yes.** A **lookup** transform with a table and default.
</details>

### 55. Identity provider
An IdP is a trusted entity that authenticates users and provides identity info to service providers.
<details><summary>Answer</summary>

**Yes.**
</details>

### 56. Privileged access campaign
Search-based campaign for Access Items, "All Access Items Returned by a Query", query `privileged:true`, reviewer = manager.
<details><summary>Answer</summary>

**Yes.** (In the API, SEARCH campaigns can't use a manager reviewer; the UI allows it.)
</details>

### 57. Terminated users still get birthright access
Review the role criteria too.
<details><summary>Answer</summary>

**Yes.** Add lifecycle state to criteria, e.g. `cloudLifecycleState = active`.
</details>

### 58. AD connector capabilities
AD connectors handle authentication and lifecycle management, including provisioning.
<details><summary>Answer</summary>

**Yes.** Pass-through auth; provisioning must be enabled (off by default and can't be undone).
</details>

### 59. Self-certification
Having an employee review their own access gives an independent review.
<details><summary>Answer</summary>

**No.** ISC prevents self-certification.
</details>

### 60. Multi-valued group attribute
Mark the schema attribute multi-valued when the connector and source model need it.
<details><summary>Answer</summary>

**Yes.**
</details>

### 61. Onboarding bundle
A lifecycle state's access-profile assignment can give new hires a standard bundle when provisioning is configured.
<details><summary>Answer</summary>

**Yes.** A lifecycle state can hold several access profiles from different sources. Roles are the preferred model for access, though.
</details>

### 62. Reviewer on leave
An authorized admin should use supported reassignment to route the work.
<details><summary>Answer</summary>

**Yes.**
</details>

### 63. SSO
Successful SSO proves every permission is appropriate.
<details><summary>Answer</summary>

**No.** SSO = authentication; governance decides whether access is right.
</details>

### 64. Requestable roles
Making a role requestable is mandatory.
<details><summary>Answer</summary>

**No.** It's an optional toggle.
</details>

### 65. Audit trail for a retained permission
Keeping reviewer identity, decision and timing improves the audit trail.
<details><summary>Answer</summary>

**Yes.**
</details>

### 66. Disconnected app revoke
A revoke decision should be followed through to confirmed fulfilment, not treated as proof of removal.
<details><summary>Answer</summary>

**Yes.** Flat file sources create manual tasks.
</details>

### 67. Unused API credential
Leaving it active forever is needed to keep audit history.
<details><summary>Answer</summary>

**No.** Delete unused PATs/API clients; history stays a record.
</details>

### 68. Shared admin password
Sharing a credential improves individual accountability.
<details><summary>Answer</summary>

**No.**
</details>

### 69. Attribute Sync and missing accounts
Attribute Sync alone creates the missing account.
<details><summary>Answer</summary>

**No.** It only updates existing, correlated accounts. Account creation comes from a provisioning trigger + Create Account.
</details>

### 70. Department mapping
The identity profile mapping determines the department value governance evaluates.
<details><summary>Answer</summary>

**Yes.**
</details>

### 71. Leave of absence
Every connected account is deleted regardless of configured lifecycle actions.
<details><summary>Answer</summary>

**No.** Only configured actions run; "All sources" can't delete.
</details>

### 72. Campaign preview
Checking population, scope and reviewers before activation helps catch misconfiguration.
<details><summary>Answer</summary>

**Yes.**
</details>

### 73. New AD groups not visible to requesters
Entitlement requests are on, segments are off. Valid step: check the source's Access Profiles page to see if the group is hidden by an access profile. ❓
<details><summary>Answer</summary>

**Yes** (bank key). No SailPoint doc found that access profiles hide entitlements. Documented fixes: run entitlement aggregation and mark the entitlement **Requestable**.
</details>

### 74. Display name vs account ID
A friendly display name can be treated as interchangeable with the unique account identifier.
<details><summary>Answer</summary>

**No.** Account ID must be unique and stable.
</details>

### 75. IGA automation
An IGA solution fully automates reviews, approvals and audits.
<details><summary>Answer</summary>

**No.** People still make review and approval decisions.
</details>

### 76. Disable vs delete
Disabling and deleting an account have the same effect.
<details><summary>Answer</summary>

**No.** Disable is reversible; delete removes the account.
</details>

### 77. Account activity view
Default sort is descending by Last Modified; admins can sort by column.
<details><summary>Answer</summary>

**Yes.**
</details>

### 78. VA communication
VAs start communication to their cluster's queue in the tenant.
<details><summary>Answer</summary>

**Yes.** The VA polls outbound.
</details>

### 79. Scheduling reports
All valid search queries can be scheduled as reports.
<details><summary>Answer</summary>

**Yes.** Save first, then subscribe (max 10 subscriptions per saved search).
</details>

### 80. Downloaded report
Last month's downloaded file updates itself as access changes.
<details><summary>Answer</summary>

**No.** It's a snapshot.
</details>

### 81. Report types
Scheduled reports are limited to identity queries.
<details><summary>Answer</summary>

**No.** Any search tab: roles, access profiles, entitlements, events, account activities.
</details>

### 82. Manager correlation
Compare HR's manager employee number to the matching identity attribute.
<details><summary>Answer</summary>

**Yes.** Also map Manager Name in the identity profile.
</details>

### 83. Test connection
A successful test guarantees schema, correlation and all provisioning are correct.
<details><summary>Answer</summary>

**No.** It only proves connectivity and authentication.
</details>

### 84. Removing an entitlement from a role
Check role change propagation before assuming existing holders lose it.
<details><summary>Answer</summary>

**Yes.** Role Change Propagation is a global setting.
</details>

### 85. Two-stage approval
Approving the manager stage removes the application-owner stage.
<details><summary>Answer</summary>

**No.** Each stage must approve.
</details>

### 86. File-only integration
Importing accounts proves the integration can write back to the app.
<details><summary>Answer</summary>

**No.** File import reads only.
</details>

### 87. Match the feature
| Description | Answer |
|---|---|
| Values needed to onboard a user in a managed system | Create Account |
| Update an identity's phone number in AD | Attribute Sync |
| Custom logic to match an account to an identity | Correlation Rule |
| Supports user management in AD | IQService |

### 88. Workflow structure
The trigger defines when it starts; actions define the work done after.
<details><summary>Answer</summary>

**Yes.** Operators handle conditions and flow.
</details>

### 89. Multiple correlated accounts
Attribute Sync can update both correlated accounts on the same source.
<details><summary>Answer</summary>

**Yes.** It updates all of them.
</details>

### 90. Department-only workflow
A filter or condition is unnecessary because the workflow listens for identity changes.
<details><summary>Answer</summary>

**No.** Identity Attributes Changed fires for any attribute; filter on department.
</details>

### 91. Removing role-derived entitlements
It always deletes the source account.
<details><summary>Answer</summary>

**No.** Revoking roles/entitlements doesn't remove accounts.
</details>

### 92. Governance groups on policies
They can only be the policy owner.
<details><summary>Answer</summary>

**No.** Also co-owner and violation owner.
</details>

### 93. Uncorrelated account
It means the account was deleted from the app.
<details><summary>Answer</summary>

**No.** It exists but wasn't matched to an identity.
</details>

### 94. Shared entitlement from two roles
Removing the first role must remove the shared entitlement regardless of the second role.
<details><summary>Answer</summary>

**No.** It stays while another role grants it.
</details>

### 95. Aggregation fails after password rotation
Check the connector's stored credentials first.
<details><summary>Answer</summary>

**Yes.**
</details>

### 96. Required identity attributes
Username, last name and work email must have a value.
<details><summary>Answer</summary>

**Yes.** uid, email, lastname are required and can't be null. uid must be unique.
</details>

### 97. Same-item conditions
Put both conditions in one nested access query to keep them on the same item.
<details><summary>Answer</summary>

**Yes.** `@access(source.name:"Active Directory" AND privileged:true)`.
</details>

### 98. Identity exception for a new hire
Check that uid, work email and last name are mapped and populated.
<details><summary>Answer</summary>

**Yes.**
</details>

### 99. Sign-off availability
Sign-off becomes available only after all required decisions are made.
<details><summary>Answer</summary>

**Yes.** Decisions can change until sign-off, then the certification is read-only.
</details>

### 100. Local change to a synced attribute
ISC may overwrite a phone number changed directly in the app with the identity value.
<details><summary>Answer</summary>

**Yes.** Attribute sync makes the account match the identity. Change it at the source of truth.
</details>

---

*Reworded study notes. Not real exam content.*
