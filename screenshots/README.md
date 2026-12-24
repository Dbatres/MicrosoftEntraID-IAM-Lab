# Screenshot Evidence

Microsoft Entra ID IAM Lab — Perfect World

The screenshots below show a simulated enterprise tenant and fictional employee accounts. Browser tabs and address bars were cropped, and personal email addresses, tenant domain, identifiers, IP addresses, and visible credentials were permanently masked. Fictional names, username prefixes, and relevant lab results remain visible. No production environment or real customer data is represented.

## Directory and security groups

1. [Entra ID overview](01-entra-id-overview.png) — Initial Entra ID Free directory and Global Administrator overview, before employee accounts were created.
2. [Entra ID created users](02-entra-id-created-users.png) — Seven directory accounts, including six fictional employees.
3. [Entra ID security groups](03-entra-id-security-groups.png) — Four assigned security groups: SG-IT, SG-HR, SG-Finance and SG-All-Employees.
4. [Entra ID group membership](04-entra-id-group-membership.png) — Direct membership of all six employees in SG-All-Employees.

## Delegated access and Help Desk operations

5. [Helpdesk Administrator role](05-helpdesk-administrator-role.png) — Helpdesk Administrator assigned to Daniela Avanzini.
6. [User Administrator role](06-user-administrator-role.png) — User Administrator assigned to Megan Skiendiel.
7. [Help Desk admin login](07-helpdesk-admin-login.png) — Daniela signed in to the Entra admin center; the directory overview identifies her Helpdesk Administrator role.
8. [Help Desk admin assigned role](08-helpdesk-admin-assigned-role.png) — Daniela’s assigned directory role and its description.
9. [Delegated password reset](09-delegated-password-reset.png) — Daniela successfully reset Lalisa Manobal’s password. The temporary password is redacted.
10. [RBAC: user creation restricted](10-rbac-user-creation-restricted.png) — Create new user is unavailable in Daniela’s Helpdesk Administrator session.
11. [RBAC: role assignment restricted](11-rbac-role-assignment-restricted.png) — Add assignments is unavailable on the Global Administrator role page in Daniela’s session.

## Authentication and MFA recovery

12. [Security Defaults enabled](12-security-defaults-enabled.png) — Tenant Security Defaults are enabled.
13. [MFA authentication method](13-mfa-authentication-method.png) — Daniela’s registered software OATH token and default TOTP method before recovery.
14. [MFA method removed](14-mfa-method-removed.png) — No usable authentication method remains after the MFA re-registration reset.
15. [MFA registration success](15-mfa-registration-success.png) — Authenticator app registration succeeded for Daniela.
16. [MFA method restored](16-mfa-method-restored.png) — Daniela’s software OATH token is visible again after re-registration.

## Account lifecycle and session management

17. [Employee account disabled](17-employee-account-disabled.png) — Lalisa’s account status is Disabled after the administrative update.
18. [Employee account restored](18-employee-account-restored.png) — Lalisa’s account status is Enabled after reactivation.
19. [Employee session revocation](19-employee-session-revocation.png) — A portal confirmation shows sign-in sessions were successfully revoked for Lalisa.
20. [Employee onboarding](20-employee-onboarding.png) — New employee Robin Kool is a member of SG-HR and SG-All-Employees.
21. [Employee offboarding](21-employee-offboarding.png) — Robin’s two group memberships were removed; no group memberships remain.

## Security log investigation

22. [Entra ID audit logs](22-entra-id-audit-logs.png) — Audit log shows successful identity and group-management operations.
23. [Password reset audit event](23-password-reset-audit-event.png) — Successful ResetPassword event identifies Daniela’s fictional username as the initiating actor.
24. [Sign-in log investigation](24-sign-in-log-investigation.png) — Successful sign-in for Daniela; basic event information is visible.
25. [Sign-in MFA authentication details](25-sign-in-mfa-authentication-details.png) — A sign-in authentication-details view records successful MFA completion.

## Account deletion

26. [Employee account soft deletion](26-employee-account-soft-deletion.png) — Robin appears in Deleted users following successful soft deletion.

[Back to project overview](../README.md)
