# Lab 9: Identity Protocols (SAML, OIDC and SCIM)

## Objective
Look at how the three main identity protocols are set up in Microsoft Entra ID: SAML for single sign-on, OIDC for modern app login, and SCIM for automatic account provisioning. SAML and OIDC were set up in the tenant, and SCIM was inspected.

## Environment
| Item | Value |
|---|---|
| Tenant | HariIAMLab (Entra ID) |
| License | Microsoft Entra ID P2 (trial) |
| SAML app | LAB09-SAML-Test (enterprise application, non-gallery) |
| OIDC app | LAB09-OIDC (app registration, single tenant) |

## The three protocols in one line each
| Protocol | What it does |
|---|---|
| **SAML** (Security Assertion Markup Language) | Single sign-on. The identity provider sends the app a signed XML assertion saying who the user is. |
| **OIDC** (OpenID Connect) | A login layer on top of OAuth 2.0. Adds an ID token that says who the user is, while the access token says what they may do. |
| **SCIM** (System for Cross-domain Identity Management) | Automatic provisioning. Creates, updates and removes user accounts in other apps. |

SAML and OIDC handle **logging in**. SCIM handles the **life of the account**.

## Steps

### 1. Create the SAML application
Enterprise applications → New application → Create your own application → "Integrate any other application you don't find in the gallery", named **LAB09-SAML-Test**.

![Enterprise app created](screenshots/01-enterprise-app-created.png)

### 2. Configure SAML single sign-on
Single sign-on → SAML → Basic SAML Configuration:
- **Identifier (Entity ID):** `https://lab09.example.test/saml`, the app's unique name, so the identity provider knows who the login is for
- **Reply URL (ACS):** `https://lab09.example.test/saml/acs`, where Entra delivers the signed login result

These are placeholder addresses, since no real service provider was available. Entra's default attribute claims (given name, surname, email, name and unique identifier) were left as they are.

![SAML configuration](screenshots/02-saml-configuration.png)

### 3. Inspect the federation metadata
Downloaded the Federation Metadata XML and opened it. It contains:
- **entityID:** who the identity provider is
- **Signing certificate (X509):** the public key an app uses to check that a message really came from Entra
- **Claim types offered:** the user details Entra can send

![SAML metadata](screenshots/03-saml-metadata.png)

### 4. Compare with OIDC
Registered an app, **LAB09-OIDC**, and opened its Endpoints panel. A single Entra tenant offers the OAuth 2.0 authorization and token endpoints, the OpenID Connect metadata document, the SAML-P sign-on endpoint and the WS-Federation endpoint side by side, so the same identity provider speaks several protocols.

![OIDC endpoints](screenshots/04-oidc-endpoints.png)

### 5. Inspect SCIM provisioning
Opened the Provisioning section of the SAML app, which shows the setup flow: connect the app, scoping filters and attribute mapping.

![SCIM provisioning overview](screenshots/05-scim-provisioning.png)

Opened the connection form for a new provisioning configuration. It asks for a **Tenant URL** and a **Secret token**, which is how Entra authenticates to an app's SCIM endpoint. Nothing was filled in or saved.

![SCIM connection settings](screenshots/06-scim-connection-settings.png)

## What was configured and what was only inspected
| Protocol | Status |
|---|---|
| SAML | **Configured:** identifier and reply URL saved on a test application |
| OIDC | **Configured:** app registered, endpoints inspected |
| SCIM | **Inspected only:** no SCIM-enabled target app was available to connect to |

The SAML test sign-in was not run, because the identifier and reply URL are placeholders and no real app is listening. SCIM is demonstrated in practice by the joiner, mover and leaver flow in Lab 10.

## Observations
- **One identity provider, many protocols.** The same tenant exposes SAML, OAuth 2.0, OIDC and WS-Federation endpoints.
- **Metadata makes setup easier.** In real deployments an app vendor supplies a metadata file, and uploading it fills in the SAML settings automatically.
- **Signatures build trust.** The app does not need a shared password with Entra. It checks the signature on each assertion against the certificate in the metadata.
- **Passwords usually stay out of SCIM.** With single sign-on, users log in through the identity provider, so SCIM mainly carries profile details.
- **Privacy:** tenant ID, application IDs, object IDs, the certificate thumbprint and the notification email are blurred in the screenshots.

## Troubleshooting
- **Test pop-up after saving the SAML settings:** Entra offers to test sign-in. It was skipped, since the placeholder URLs would fail.
- **Provisioning page looks empty:** it is a setup guide. Nothing is provisioned until a target app is connected.

## Key takeaway
SAML and OIDC answer "who is this user, and may they log in?". SCIM answers "does this user have an account, and is it up to date?". An IAM team needs both.