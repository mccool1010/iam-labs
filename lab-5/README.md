# Lab 5: B2B Guest Access with Microsoft Entra ID

Invited an external user into my Microsoft Entra tenant, completed the guest invitation process, and tested what the guest could see before and after being assigned an enterprise application.

## Objective

Learn how Entra B2B guest invitations work, how a guest gets access to an application, and what changes in the guest's My Apps portal after assignment.

## Architecture

| Component | Details |
|---|---|
| Identity provider | Microsoft Entra ID |
| Guest account | `Guest-Lab` (external email account) |
| User type | Guest |
| Initial group / directory role assignments | None |
| Test application | `Lab05-Guest-Access-Test` |
| Application assignment | `Guest-Lab` — User |
| Sign-on method | Linked Sign-On |
| Sign-on URL | `https://example.com` |
| Test portal | Microsoft My Apps |

## Folder Structure

```text
lab-5-guest-access/
├── screenshots/
│   ├── 01-guest-user-type.png
│   ├── 02-no-role-assignments.png
│   ├── 03-guest-invitation-review.png
│   ├── 04-guest-account-created.png
│   ├── 05-guest-pending-acceptance.png
│   ├── 06-guest-consent-screen.png
│   ├── 07-guest-invitation-accepted.png
│   ├── 08-guest-no-app-access.png
│   ├── 09-test-application-created.png
│   ├── 10-guest-app-assignment.png
│   ├── 11-linked-sign-on-configured.png
│   ├── 12-guest-app-visible.png
│   └── 13-example-domain-opened.png
└── README.md
```

## Setup and Tests

### 1. Invite the guest

1. Opened **Microsoft Entra admin center → Users → New user → Invite external user**.
2. Entered an external email address and set the display name to `Guest-Lab`.
3. Kept **User type** as **Guest**.
4. Left group and directory role assignments empty.
5. Added an invitation message, reviewed the details, and sent the invitation.

The new guest appeared in the Entra user directory.

![Guest user type](screenshots/01-guest-user-type.png)
![No initial group or role assignments](screenshots/02-no-role-assignments.png)
![Invitation review](screenshots/03-guest-invitation-review.png)
![Guest in the user directory](screenshots/04-guest-account-created.png)

### 2. Accept the invitation

The guest's profile initially showed **Pending acceptance**. I opened the invitation using the external account, reviewed the Microsoft consent screen, and accepted it.

Afterward, the guest profile showed **Invitation state: Accepted**.

![Invitation pending acceptance](screenshots/05-guest-pending-acceptance.png)
![Guest consent screen](screenshots/06-guest-consent-screen.png)
![Invitation accepted](screenshots/07-guest-invitation-accepted.png)

### 3. Check access before assignment

I opened **My Apps** with the guest account. There were no applications displayed at this point.

![My Apps before assignment](screenshots/08-guest-no-app-access.png)

### 4. Create a test app and assign the guest

1. Created an enterprise application named `Lab05-Guest-Access-Test`.
2. Opened its **Users and groups** section.
3. Added `Guest-Lab` with the application role **User**.

![Test enterprise application](screenshots/09-test-application-created.png)
![Guest assigned to the application](screenshots/10-guest-app-assignment.png)

### 5. Test the app in My Apps

I set the application's **Linked Sign-On** URL to `https://example.com` and saved it.

When I checked My Apps again as the guest, the `Lab05-Guest-Access-Test` tile was visible. Clicking the tile opened `example.com`, which was the URL I configured.

This was a test of **application assignment and launching a linked URL**. Linked Sign-On does not sign the guest into the destination website, so I did not test full SSO here.

![Linked Sign-On configuration](screenshots/11-linked-sign-on-configured.png)
![Application visible in My Apps](screenshots/12-guest-app-visible.png)
![Configured URL opened](screenshots/13-example-domain-opened.png)

## Test Cases

| # | Test | Expected | Result |
|---|---|---|---|
| 1 | Invite an external account | Guest appears in Entra users | Pass |
| 2 | Check invitation status | Pending acceptance before redemption | Pass |
| 3 | Accept the invitation | Invitation state changes to Accepted | Pass |
| 4 | Open My Apps before assignment | No test application shown | Pass |
| 5 | Create enterprise application | Test app appears in Entra | Pass |
| 6 | Assign guest to application | Guest listed with User role | Pass |
| 7 | Configure Linked Sign-On | URL saves successfully | Pass |
| 8 | Open My Apps after assignment | Test app tile appears | Pass |
| 9 | Click app tile | Browser opens `example.com` | Pass |

## Guest Access Flow

```mermaid
flowchart TD
    A[Admin invites external user] --> B[Guest account created]
    B --> C[Invitation pending]
    C --> D[External user accepts invitation]
    D --> E[Invitation accepted]
    E --> F[My Apps has no assigned test app]
    F --> G[Admin assigns guest to enterprise app]
    G --> H[App tile appears in My Apps]
    H --> I[Guest clicks tile]
    I --> J[Configured example.com URL opens]
```

## Observations

- **Inviting a guest doesn't automatically assign an application.** My Apps was empty until I assigned the test app.
- **Invitation status changed after redemption.** I captured both Pending acceptance and Accepted.
- **The guest did not need a directory admin role.** I left the invitation's group and directory role assignments empty. The later **User** role was for the application.
- **The app appeared after assignment.** I checked My Apps before and after to confirm the difference.
- **Linked Sign-On is just a link.** It opened the URL I set, rather than authenticating the guest to a separate service.

## Troubleshooting and Things I Checked

- **Guest account existed but the invitation was still pending:** I needed to open and accept the invitation from the external account. Creating the account alone wasn't the end of the flow.
- **No apps in the guest's My Apps portal:** I checked the enterprise application's **Users and groups** page and assigned the guest. The app tile appeared afterward.
- **Clicking the app opened `example.com`:** That was expected because I had configured it as the Linked Sign-On URL. It wasn't an authentication failure.
- **Identity verification still showed “Not verified”:** The guest overview showed this even after the invitation was accepted. I recorded the invitation status separately instead of treating the two labels as the same thing.

## Security Notes

- I gave the guest no directory administrator role and only assigned the test application needed for this lab.
- In a real organization, guest access should be reviewed and removed when it is no longer needed.
- A real SSO test would need an application integrated with Entra using a supported authentication protocol, plus sign-in and access-control checks. That was outside this lab.
- Email addresses and account identifiers are obscured in the screenshots. Screenshots should be checked again before publishing.

## Conclusion

I invited an external guest, accepted the B2B invitation, and verified that the guest's My Apps dashboard changed after I assigned a test enterprise application. I also configured Linked Sign-On and confirmed that the application tile opened the expected URL. The main thing I learned was that **guest onboarding and application assignment are separate steps**.
