# Lab 10: Joiner, Mover, Leaver (Identity Lifecycle)

## Objective
Manually walk one user through the full identity lifecycle in Microsoft Entra ID: joining the organization, changing roles, and leaving. This is the same lifecycle that SCIM provisioning (Lab 9) automates.

## Environment
Microsoft Entra ID tenant, test user Eve Joiner, security groups LAB07-Finance-App-Access and LAB10-Marketing-Access.

## Joiner
Created Eve Joiner with job title Finance Analyst and department Finance, using an auto-generated password. Assigned her to LAB07-Finance-App-Access during creation, so she had the access her role needs from day one.

Screenshots 01 to 03 show the user list, her properties, and her group membership.

## Mover
Eve moved from Finance to Marketing. I updated her job title to Marketing Executive and department to Marketing, created the security group LAB10-Marketing-Access, added her to it, and removed her from the Finance group. Access should follow the role. Leaving the old Finance access in place is how privilege creep happens.

Screenshots 04 to 06 show her updated properties, her groups after the swap, and the Marketing group's member list.

## Leaver
When Eve leaves, the order matters:

1. Revoked her sessions so existing sign-ins stop working.
2. Disabled the account by unchecking Account enabled.
3. Removed her from LAB10-Marketing-Access so no group-based access remains.

Screenshots 07 and 08 show the disabled account and the empty Marketing group.

## Key takeaways
Access should be granted by role at joining, adjusted when the role changes, and fully removed on exit, in an order that cuts off live sessions first. Doing this by hand shows why automated provisioning like SCIM matters at scale: each of these steps is a place where a manual process can be forgotten.

## Notes
Tenant IDs, object IDs, and other identifiers in the screenshots are blurred. SCIM was only inspected in Lab 9, so this lab demonstrates the lifecycle manually rather than through automation.