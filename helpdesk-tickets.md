
# Simulated Help Desk Tickets

These scenarios were completed in a Microsoft Entra ID lab environment for the fictional company Perfect World.

## INC-001 — Password Reset
- User: Lalisa Manobal
- Issue: User requires a password reset.
- Action: Reset password using a delegated Helpdesk Administrator account.
- Result: Password reset completed successfully.
- Evidence: [Screenshot](screenshots/09-delegated-password-reset.png)

## INC-002 — MFA Recovery
- User: Daniela Avanzini
- Issue: User requires MFA re-registration.
- Action: Required MFA re-registration and verified the removal of the existing authentication method.
- Result: Authenticator successfully registered again.
- Evidence: [Screenshot](screenshots/16-mfa-method-restored.png)

## INC-003 — Insufficient Administrative Permissions
- User: Daniela Avanzini
- Issue: Unable to assign privileged administrative roles.
- Action: Reviewed assigned roles and administrative restrictions.
- Result: Confirmed the Global Administrator assignment option was unavailable.
- Evidence: [Screenshot](screenshots/11-rbac-role-assignment-restricted.png)

## REQ-001 — Employee Onboarding
- User: Robin Kool
- Action: Created an employee account and assigned appropriate departmental security groups.
- Result: HR and employee group memberships verified.
- Evidence: [Screenshot](screenshots/20-employee-onboarding.png)

## REQ-002 — Employee Offboarding
- User: Robin Kool
- Action: Disabled the account, revoked sessions, removed group memberships, and deleted the account.
- Result: Account appeared under Deleted Users.
- Evidence: [Screenshot](screenshots/26-employee-account-soft-deletion.png)

## INC-004 — Security Log Investigation
- Action: Reviewed audit and sign-in logs to investigate password reset and authentication activity.
- Result: Identified successful administrative and MFA events.
- Evidence: [Screenshot](screenshots/23-password-reset-audit-event.png)
