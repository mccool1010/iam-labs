# Lab 7: Access Reviews (Recertifying Group Membership)

## Objective
Check whether the members of a group still need their access, approve the ones who do, deny the one who doesn't, and let Entra remove the denied user automatically.

## Environment
| Item | Value |
|---|---|
| Tenant | HariIAMLab (Entra ID) |
| License | Microsoft Entra ID P2 (trial) |
| Reviewer | Hari Krishna (admin, acting as the finance manager) |
| Group | LAB07-Finance-App-Access (Security, assigned) |
| Members | Alice Lab, Carol Lab, David Lab |

## Why access reviews
Access tends to pile up. People change teams or roles and keep permissions they no longer need. An access review asks a named person to confirm, on a schedule, that each member still needs access. Anything denied is removed, and every decision is recorded.

Lab 6 (PIM) controls how admin access is granted. Lab 7 checks whether people should still have the access they already hold.

## Steps

### 1. Create the group
Groups → New group → Security, named **LAB07-Finance-App-Access**, members Alice, Carol and David.

![Group members](screenshots/01-group-members.png)

### 2. Create the access review
Identity governance → Access reviews → New access review → **Resource review**
- Review type: **Teams + Groups**, group LAB07-Finance-App-Access, scope **All users**
- Reviewer: **Hari Krishna** (selected user)
- Duration: **1 day**, recurrence: **One time**

![Reviewers and timeline](screenshots/02-review-reviewers.png)

Settings:
- **Auto apply results to resource:** on
- **If reviewers don't respond:** No change
- **Decision helper:** No sign-in within 30 days
- **Justification required:** on

![Completion settings](screenshots/03-review-completion-settings.png)
![Review created](screenshots/04-review-created.png)

### 3. Make the decisions
myaccess.microsoft.com → Access reviews → LAB07-Finance-Access-Review

| User | Entra recommendation | My decision | Reason |
|---|---|---|---|
| Alice Lab | Approve | **Approved** | Still in the finance team |
| Carol Lab | Deny (inactive user) | **Approved** | Still in the finance team |
| David Lab | Deny (inactive user) | **Denied** | Moved to another team, no longer needs access |

![Review decisions](screenshots/05-review-decisions.png)

### 4. Complete the review
Stopped the review early instead of waiting the full day. Status changed to **Complete**: 2 approved, 1 denied, 0 not reviewed.

![Review results overview](screenshots/06-review-results.png)

### 5. Results applied automatically
Because auto-apply was on, Entra applied the results by itself after completion (the manual **Apply** button stays disabled). It took a while, and the list later showed **Result applied**.

![Review status: result applied](screenshots/07-review-status-applied.png)

The Results page records who applied it and the outcome for each user. David's row shows "Successfully removed from membership".

![Results applied](screenshots/08-review-results-applied.png)

### 6. Confirm the removal
The group now contains only Alice and Carol. David was removed automatically.

![David removed from the group](screenshots/09-david-removed.png)

## Verification
| Check | Expected | Result |
|---|---|---|
| Reviewer can see all members | Alice, Carol, David listed | ✅ Pass |
| Decisions need a reason | Justification required | ✅ Pass |
| Review completes with all decisions | 2 approved, 1 denied | ✅ Pass |
| Results apply automatically | Applied by Access Reviews, no manual action | ✅ Pass |
| Denied user loses access | David removed from the group | ✅ Pass |

## Observations
- **Recommendations are only advice.** Entra flagged Carol and David as inactive because they had never signed in. I overrode the recommendation for Carol: the helper flags accounts, but a person makes the decision.
- **Auto-apply takes time.** After the review completed, the results took a while to apply in the background. The manual Apply button stays greyed out when auto-apply is on.
- **"If reviewers don't respond: No change"** is the safe default for a lab. In production, some teams choose "Remove access" so that unreviewed access doesn't stay by default.
- **Privacy:** user emails, object IDs and the review ID are blurred in the screenshots.

## Troubleshooting
- **Review stuck on "Not started" or "Initializing":** new reviews take a few minutes to become active. Refreshing the list shows when it is ready.
- **Apply button greyed out:** expected when auto-apply is enabled. Results apply on their own after completion.
- **Removed user still in the group:** auto-apply runs in the background. The Results page shows "Applied by" and "Applied date" once it has finished.

## Key takeaway
Access reviews turn "who still needs this?" into a scheduled, recorded decision, so leftover access is removed rather than forgotten.