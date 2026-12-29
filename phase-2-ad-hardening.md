# Phase 2: Active Directory Hardening

**Objective:** Secure the Active Directory environment using enterprise-grade security policies and audit logging.

---

## Tools Used

- Group Policy Management Console (GPMC)
- Windows Server 2022
- Active Directory Users and Computers

---

## Steps Performed

1. Created a Group Policy Object named "Password Policy"
2. Configured password complexity requirements
3. Implemented account lockout protections
4. Enabled advanced audit logging policies
5. Disabled the built-in Administrator account
6. Applied Group Policies to domain systems
7. Verified policy application using `gpupdate`

---

## Security Policies Configured

### Password Policy

| Setting | Value |
|---|---|
| Minimum Password Length | 14 characters |
| Password Complexity | Enabled |
| Password History | 20 passwords |
| Maximum Password Age | 0 (passwords do not expire) |

### Account Lockout Policy

| Setting | Value |
|---|---|
| Lockout Threshold | 5 attempts |
| Lockout Duration | 15 minutes |
| Reset Counter | 10 minutes |

---

## Audit Policies Enabled

| Audit Policy |
|---|
| Audit Logon |
| Audit Credential Validation |
| Audit Account Lockout |
| Audit User Account Management |
| Audit File System |
| Audit Policy Changes |
| Audit Sensitive Privilege Use |


![Advanced audit policy settings](assets/Audit-Policies-Enabled.png)

*Figure 1. Credential Validation set to audit success and failure. The highlighted categories contain the other policies listed above. Kerberos auditing was not configured in this capture and is planned.*

---

## Skills Demonstrated

- Active Directory Hardening
- Group Policy Management
- Security Policy Configuration
- Windows Audit Logging
- Authentication Security

---

## Lessons Learned

This phase demonstrated the importance of enforcing centralized security policies in enterprise environments.

Strong password and lockout policies significantly reduce the risk of brute-force attacks. The 5-attempt lockout threshold is designed to slow password-guessing tools such as Hydra, used in Phase 4. Testing the lockout itself is planned for the next rebuild.
