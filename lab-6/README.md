# Lab 6: Privileged Identity Management (Just-in-Time Admin Access)

## Objective
Give a helpdesk user admin rights only when needed. Bob Lab is made **eligible** for the User Administrator role instead of holding it permanently. To use it, he must activate the role, pass MFA, give a reason, and the role switches off by itself after one hour.

## Environment
| Item | Value |
|---|---|
| Tenant | HariIAMLab (Entra ID) |
| License | Microsoft Entra ID P2 (trial) |
| Admin account | Hari Krishna (Global Administrator) |
| Test user | Bob Lab (helpdesk persona) |
| Role | User Administrator |
| Scope | Directory |

## Why PIM
A permanent admin account is a permanent target. If it is phished, the attacker gets admin rights straight away. With PIM:
- Bob has **no admin rights by default**
- Activation needs **MFA** and a **written reason**
- Access **expires after 1 hour**
- Every step is **logged** for audit

This follows the principle of least privilege and removes standing access.

## Steps

### 1. Make Bob eligible (not active)
PIM → Microsoft Entra roles → Roles → **User Administrator** → Add assignments
- Member: Bob Lab
- Assignment type: **Eligible**
- Permanently eligible: **off**, eligibility ends 27/12/2026 (time-bound, matching the trial)

![Eligible assignment settings](screenshots/01-eligible-assignment-settings.png)
![Bob under eligible assignments](screenshots/02-bob-eligible-assignment.png)
![Bob not in active assignments](screenshots/03-bob-not-in-active-assignments.png)

### 2. Set activation rules
User Administrator → Settings → Edit → Activation
- Activation maximum duration: **1 hour** (default was 8)
- On activation, require: **Azure MFA**
- Require justification on activation: **on**
- Require approval: off (kept simple for this lab)

![Activation settings](screenshots/04-activation-settings.png)

### 3. Activate the role as Bob
Signed in as Bob in a private window → PIM → My roles → User Administrator → **Activate**
- Completed MFA
- Reason: "Reset password for helpdesk ticket 101"
- Duration: 1 hour

![Bob sees the eligible role](screenshots/05-bob-eligible-role-activate.png)
![Role active with end time](screenshots/06-bob-role-active.png)

### 4. Confirm the new permissions
As Bob, opened Carol Lab's profile. **Reset password**, Edit and Delete were now available, which a normal user cannot do.

![Bob can reset passwords](screenshots/07-bob-can-reset-password.png)

### 5. Check the audit trail
Admin → PIM → Microsoft Entra roles → Activity → **Resource audit**

![PIM audit trail](screenshots/08-pim-audit-trail.png)
![Activation details with reason](screenshots/09-activation-justification.png)

## Verification
| Check | Expected | Result |
|---|---|---|
| Bob has no admin rights before activation | Listed only under Eligible | ✅ Pass |
| Activation requires MFA | MFA prompt completed | ✅ Pass |
| Activation requires a reason | Reason recorded | ✅ Pass |
| Activation is time-limited | Expires 1 hour after activation | ✅ Pass (10:57 PM) |
| Bob can perform user admin tasks while active | Reset password available | ✅ Pass |
| Every action is logged | Audit shows assign, settings change, request, activation | ✅ Pass |

## Observations
- **Eligible vs active:** eligible means "can request", active means "has it now". Bob only ever held the role for the hour he asked for.
- **MFA at sign-in:** Bob completed MFA during the activation flow, which satisfied the PIM requirement.
- **Directory scope:** User Administrator applied tenant-wide here. In a real organisation this could be narrowed to one department with an administrative unit.
- **Approval:** turning on "Require approval" would add a second person to every activation. Useful for highly privileged roles like Global Administrator.
- **Privacy:** lab emails, object IDs and the correlation ID are blurred in the screenshots.

## Troubleshooting
- **`aka.ms/myroles` opened a Bing search:** the browser treated it as a search term. Typing the full `https://aka.ms/myroles`, or going through Identity governance → PIM → My roles, works.
- **"End date cannot be earlier than start":** the date field uses US format (MM/DD/YYYY). Picking the date from the calendar avoids this.
- **New permissions not showing straight away:** roles can take a minute to apply after activation. Refreshing the page fixes it.

## Key takeaway
PIM turns admin access from something a user always has into something they borrow for a short time, with MFA, a reason and a full audit trail.