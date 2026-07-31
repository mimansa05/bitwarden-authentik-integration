# Bitwarden + Authentik Integration Proposal

> **Version:** 1.0  
> **Author:** Mimansa Sharma  
> **Status:** Draft  
> **Target Audience:** Engineering Team

---

# Table of Contents

1. Executive Summary
2. Problem Statement
3. Existing Secret Sharing Methods
4. Why Bitwarden?
5. Why Authentik?
6. Why OpenID Connect (OIDC)?
7. Solution Overview

---

# Executive Summary

Engineering teams regularly exchange sensitive information such as:

- Database credentials
- API keys
- SSH private keys
- Cloud credentials
- Certificates
- One-time secrets

Sharing these secrets through chat applications or email introduces unnecessary security risks and makes centralized management difficult.

Initially, **Say No More** was considered as a lightweight secret-sharing solution. However, after evaluating long-term engineering requirements—including centralized credential management, Single Sign-On (SSO), user lifecycle management, organizational access control, and scalability—**Bitwarden** was selected as the preferred solution.

To centralize authentication across internal services, **Authentik** will be used as the Identity Provider (IdP), with **OpenID Connect (OIDC)** serving as the authentication protocol.

---

# Problem Statement

Developers frequently need to exchange confidential information.

Examples include:

- Database Passwords
- AWS Credentials
- Azure Secrets
- API Keys
- GitHub Personal Access Tokens
- SSH Keys
- Certificates

Many organizations still share these secrets using:

- Slack
- Microsoft Teams
- WhatsApp
- Email

These platforms are not designed for secure credential management.

Common problems include:

- Permanent chat history
- No secret expiration
- Easy forwarding
- Screenshot risk
- Difficult user offboarding
- No centralized audit trail

---

# Existing Secret Sharing Workflow

```mermaid
flowchart LR

A["Developer A"]
B["Slack / Teams / Email"]
C["Developer B"]

A --> B
B --> C
```

### Limitations

- Secrets remain in chat history.
- Messages can be forwarded.
- No expiration mechanism.
- No centralized access control.
- Credentials become difficult to rotate.

---

# Proposed Workflow

```mermaid
flowchart LR

A["Developer A"]
B["Bitwarden Send"]
C["Encrypted Share Link"]
D["Developer B"]

A --> B
B --> C
C --> D
```

### Advantages

- End-to-end encrypted sharing
- Configurable expiration
- Password-protected links
- Centralized management
- Better auditability

---

# Existing Solutions Comparison

| Feature | Say No More | OneTimeSecret | Bitwarden |
|----------|-------------|---------------|------------|
| Secret Sharing | ✅ | ✅ | ✅ |
| Password Vault | ❌ | ❌ | ✅ |
| Organizations | ❌ | ❌ | ✅ |
| SSO Support | ❌ | ❌ | ✅ |
| Browser Extension | ❌ | ❌ | ✅ |
| Mobile Support | ❌ | ❌ | ✅ |
| Self Hosted | ✅ | ✅ | ✅ |

---

# Why Bitwarden?

Bitwarden provides much more than temporary secret sharing.

## 1. Password Vault

Supports secure storage of:

- Database credentials
- API Keys
- Cloud credentials
- SSH Keys
- Certificates
- Personal Access Tokens

---

## 2. Bitwarden Send

Provides:

- Secure links
- Link expiration
- Password protection
- File sharing
- Secure deletion

---

## 3. Organizations

Bitwarden supports centralized organizations.

Example:

```text
Engineering
│
├── Backend
├── Frontend
├── DevOps
└── Security
```

Each team can have dedicated collections with independent permissions.

---

## 4. Cross Platform

Available on:

- Web
- Windows
- Linux
- macOS
- Android
- iOS
- Chrome
- Firefox
- Edge

---

## 5. Enterprise Features

Bitwarden includes:

- Role Based Access Control
- Audit Logs
- Organization Management
- Shared Collections
- Secure Password Generator
- Multi-Factor Authentication
- Secure Secret Sharing

---

# Why Not Continue with Say No More?

Say No More is an excellent lightweight application for temporary secret sharing.

However, it focuses only on one use case.

As infrastructure grows, engineering teams typically require:

- Password management
- Shared vaults
- Team collections
- User provisioning
- Audit logs
- Browser integration
- Single Sign-On

Bitwarden already provides these capabilities in a single platform, reducing operational complexity.

---

# Why Authentik?

As organizations grow, maintaining separate user accounts for every internal application becomes difficult.

Example:

```mermaid
flowchart TD

A["User"]

A --> B["Bitwarden Login"]
A --> C["Grafana Login"]
A --> D["Jenkins Login"]
A --> E["Harbor Login"]
A --> F["SonarQube Login"]
```

Problems:

- Multiple passwords
- Multiple MFA configurations
- Separate user databases
- Repeated onboarding
- Repeated offboarding

---

# Centralized Authentication

Authentik acts as the organization's Identity Provider.

```mermaid
flowchart TD

A["User"]

A --> B["Authentik"]

B --> C["Bitwarden"]
B --> D["Grafana"]
B --> E["Jenkins"]
B --> F["Harbor"]
B --> G["SonarQube"]
```

Benefits:

- Single Sign-On (SSO)
- Centralized Multi-Factor Authentication
- Unified identity management
- Easier onboarding
- Easier offboarding

---

# Why OpenID Connect (OIDC)?

Several authentication protocols are available.

The most common are:

- OpenID Connect (OIDC)
- SAML

---

## OIDC vs SAML

| Feature | OIDC | SAML |
|----------|------|------|
| Format | JSON | XML |
| Token Type | JWT | XML Assertion |
| REST Friendly | ✅ | ❌ |
| Mobile Friendly | ✅ | Limited |
| Easier Configuration | ✅ | ❌ |
| Modern Applications | ✅ | Limited |

---

## Why OIDC?

OIDC was selected because:

- Native support in Authentik
- Native support in Bitwarden
- JWT-based authentication
- Simpler configuration
- Better cloud-native compatibility
- Easier debugging
- Industry standard for modern applications

---

# High-Level Decision Flow

```mermaid
flowchart TD

A["Need Secure Secret Sharing"]

A --> B{"Evaluate Solutions"}

B --> C["Say No More"]
B --> D["Bitwarden"]

C --> E["One-Time Secret Sharing Only"]

D --> F["Password Vault"]

F --> G["Need Central Authentication"]

G --> H["Authentik"]

H --> I["OIDC"]

I --> J["Recommended Solution"]
```

---

# Summary

The recommended architecture consists of:

- **Bitwarden** for password management and secure secret sharing.
- **Bitwarden Send** for temporary encrypted sharing.
- **Authentik** as the centralized Identity Provider.
- **OpenID Connect (OIDC)** for Single Sign-On.

The next section describes the system architecture, authentication flow, deployment model, and integration details.

# 8. Proposed Architecture

The proposed solution separates **authentication**, **authorization**, and **secret management** into independent components.

Instead of Bitwarden managing user credentials directly, authentication is delegated to **Authentik** through **OpenID Connect (OIDC)**.

This approach improves:

- Security
- Scalability
- Centralized identity management
- Easier onboarding and offboarding
- Better maintainability

---

# System Architecture

```mermaid
flowchart LR

U["Engineer"]

B["Browser"]

RP["Reverse Proxy"]

BW["Bitwarden"]

AK["Authentik"]

DB["PostgreSQL"]

U --> B

B --> RP

RP --> BW

RP --> AK

BW <-->|OIDC| AK

BW --> DB

AK --> DB
```

---

# Architecture Components

| Component | Responsibility |
|------------|---------------|
| Engineer | Uses Bitwarden |
| Browser | Sends HTTP Requests |
| Reverse Proxy | Routes traffic securely |
| Bitwarden | Secret Management |
| Authentik | Identity Provider |
| PostgreSQL | Persistent Storage |

---

# Component Responsibilities

## Browser

Responsible for

- Opening Bitwarden
- Redirecting to Authentik
- Receiving JWT
- Accessing Vault

---

## Reverse Proxy

Responsibilities

- HTTPS termination
- SSL certificates
- Request routing
- Security headers
- Rate limiting

---

## Bitwarden

Responsibilities

- Vault management
- Password storage
- Bitwarden Send
- Collection management
- Authorization

Bitwarden **does not authenticate users directly** after SSO is enabled.

---

## Authentik

Responsibilities

- User Authentication
- MFA
- Identity Management
- JWT Token Generation
- Session Management

---

## PostgreSQL

Stores

- Encrypted Vault
- Organizations
- Collections
- User Metadata
- Application Configuration

No plaintext passwords are stored.

---

# High-Level Authentication Flow

```mermaid
flowchart TD

A["User Opens Bitwarden"]

B["Redirect to Authentik"]

C["User Authentication"]

D["Generate JWT"]

E["Return to Bitwarden"]

F["Validate JWT"]

G["Open Vault"]

A --> B

B --> C

C --> D

D --> E

E --> F

F --> G
```

---

# Authentication Sequence

```mermaid
sequenceDiagram

participant User
participant Browser
participant Bitwarden
participant Authentik
participant Database

User->>Browser: Open Bitwarden

Browser->>Bitwarden: GET /

Bitwarden-->>Browser: Redirect to Authentik

Browser->>Authentik: Authentication Request

Authentik-->>Browser: Login Page

Browser->>Authentik: Username + Password + MFA

Authentik-->>Browser: Authorization Code

Browser->>Bitwarden: Authorization Code

Bitwarden->>Authentik: Exchange Code for Tokens

Authentik-->>Bitwarden: ID Token + Access Token

Bitwarden->>Database: Load Vault

Database-->>Bitwarden: Encrypted Vault

Bitwarden-->>Browser: Dashboard

Browser-->>User: Vault Available
```

---

# Authentication Process Explained

### Step 1

The user navigates to:

```
https://bitwarden.company.com
```

---

### Step 2

Bitwarden detects that Single Sign-On is enabled.

Instead of requesting credentials, Bitwarden redirects the browser to Authentik.

---

### Step 3

Authentik displays the login page.

The user enters:

- Username
- Password
- Multi-Factor Authentication (if enabled)

---

### Step 4

Authentik validates the credentials against its configured identity source.

If authentication succeeds, Authentik issues:

- Authorization Code

---

### Step 5

Bitwarden exchanges the Authorization Code for:

- ID Token
- Access Token

This communication occurs server-to-server.

---

### Step 6

Bitwarden validates:

- Signature
- Issuer
- Audience
- Expiration
- Nonce

If validation succeeds, the user session is created.

---

### Step 7

Bitwarden loads the user's encrypted vault and displays the dashboard.

---

# OpenID Connect Authorization Code Flow

```mermaid
flowchart LR

A["Browser"]

B["Bitwarden"]

C["Authentik"]

D["Authorization Code"]

E["JWT Tokens"]

A --> B

B --> C

C --> D

D --> B

B --> E

E --> A
```

---

# Authorization Flow

Authentication determines **who the user is**.

Authorization determines **what the user can access**.

```mermaid
flowchart LR

A["JWT Token"]

B["User Groups"]

C["Role Mapping"]

D["Collections"]

E["Vault Access"]

A --> B

B --> C

C --> D

D --> E
```

Example:

| User Group | Collection |
|------------|------------|
| Backend | Backend Vault |
| DevOps | Infrastructure Vault |
| Security | Security Vault |

---

# Deployment Architecture

```mermaid
flowchart TD

Internet["Internet"]

Proxy["Reverse Proxy"]

Bitwarden["Bitwarden"]

Authentik["Authentik"]

BitwardenDB["Bitwarden Database"]

AuthentikDB["Authentik Database"]

Internet --> Proxy

Proxy --> Bitwarden

Proxy --> Authentik

Bitwarden --> BitwardenDB

Authentik --> AuthentikDB
```

---

# Network Communication

| Source | Destination | Protocol |
|---------|-------------|----------|
| Browser | Reverse Proxy | HTTPS |
| Reverse Proxy | Bitwarden | HTTPS |
| Reverse Proxy | Authentik | HTTPS |
| Bitwarden | Authentik | HTTPS (OIDC) |
| Bitwarden | PostgreSQL | TCP |
| Authentik | PostgreSQL | TCP |

---

# Trust Relationship

```mermaid
flowchart TD

User["User"]

Authentik["Authentik"]

Bitwarden["Bitwarden"]

Vault["Encrypted Vault"]

User --> Authentik

Authentik -->|Signed JWT| Bitwarden

Bitwarden --> Vault
```

Key observations:

- Authentik is the **trusted Identity Provider**.
- Bitwarden never receives the user's password.
- Authentication is handled entirely by Authentik.
- Bitwarden only validates the signed JWT before granting access.

---

# Why This Architecture?

This architecture follows the **Separation of Concerns** principle.

| Layer | Responsibility |
|--------|---------------|
| Identity | Authentik |
| Secret Management | Bitwarden |
| Data Storage | PostgreSQL |
| Traffic Routing | Reverse Proxy |
| Client Access | Browser |

Separating authentication from secret management simplifies administration, strengthens security, and allows additional internal applications (such as Grafana, Jenkins, Harbor, and SonarQube) to reuse the same SSO infrastructure without maintaining separate user databases.

# 9. Implementation Guide

This section describes the configuration required to integrate **Bitwarden** with **Authentik** using **OpenID Connect (OIDC)**.

The integration consists of two major components:

1. Configure Authentik as the Identity Provider (IdP)
2. Configure Bitwarden as the OIDC Client

Once configured, users will authenticate through Authentik while Bitwarden will trust the identity information contained in the issued JWT.

---

# Integration Overview

```mermaid
flowchart LR

A["Administrator"]

B["Configure Authentik"]

C["Configure Bitwarden"]

D["OIDC Integration"]

E["Single Sign-On"]

A --> B
A --> C

B --> D
C --> D

D --> E
```

---

# Prerequisites

Before starting the integration, ensure the following services are available.

| Component | Requirement |
|------------|-------------|
| Bitwarden | Self-hosted |
| Authentik | Running |
| PostgreSQL | Configured |
| Reverse Proxy | Nginx / Traefik |
| HTTPS | Enabled |
| DNS | Configured |

Example Domains

| Service | URL |
|----------|-----|
| Authentik | https://auth.company.com |
| Bitwarden | https://bitwarden.company.com |

---

# Step 1 — Configure Authentik

Authentik will function as the Identity Provider (IdP).

Responsibilities:

- User Authentication
- MFA
- Session Management
- JWT Generation
- User Identity

---

# Create an Application

Navigate to

```
Applications
→ Create
```

Example

| Field | Value |
|-------|-------|
| Name | Bitwarden |
| Slug | bitwarden |
| Provider | OpenID Connect |

Purpose

This application represents Bitwarden inside Authentik.

---

# Application Architecture

```mermaid
flowchart TD

A["Authentik"]

B["Application"]

C["Bitwarden"]

A --> B

B --> C
```

---

# Create an OpenID Connect Provider

Inside the application create a Provider.

The provider generates:

- Client ID
- Client Secret
- Discovery Endpoint
- Authorization Endpoint
- Token Endpoint

These values will later be configured inside Bitwarden.

---

# OIDC Provider

```mermaid
flowchart LR

A["Authentik"]

B["OIDC Provider"]

C["Client ID"]

D["Client Secret"]

E["Discovery Endpoint"]

A --> B

B --> C

B --> D

B --> E
```

---

# Configure Redirect URI

Example

```
https://bitwarden.company.com/identity/connect/oidc-signin
```

### Why is Redirect URI Required?

After successful authentication, Authentik needs to know where the user should be redirected.

Without this configuration:

- Authorization fails
- Token exchange fails
- Login cannot complete

---

# Authentication Flow

```mermaid
flowchart LR

A["Login"]

B["Authentik"]

C["Redirect URI"]

D["Bitwarden"]

A --> B

B --> C

C --> D
```

---

# Configure Scopes

Recommended scopes

| Scope | Description |
|---------|-------------|
| openid | Required for OIDC |
| profile | User profile |
| email | User email |
| groups | Group information |

---

# JWT Claims

Claims are pieces of information contained inside the ID Token.

Example

```json
{
  "sub": "12345",
  "email": "user@company.com",
  "name": "John Doe",
  "groups": [
    "Engineering"
  ]
}
```

---

# JWT Structure

```mermaid
flowchart LR

A["JWT"]

A --> B["Header"]

A --> C["Payload"]

A --> D["Signature"]
```

The payload contains user identity information while the signature guarantees authenticity.

---

# Step 2 — Configure Bitwarden

Bitwarden acts as an **OIDC Client**.

Instead of requesting usernames and passwords directly, Bitwarden redirects users to Authentik.

---

# Bitwarden Authentication Flow

```mermaid
flowchart TD

A["User"]

B["Bitwarden"]

C["Authentik"]

D["JWT"]

E["Vault"]

A --> B

B --> C

C --> D

D --> B

B --> E
```

---

# Enable Single Sign-On

Navigate to

```
Settings

↓

Single Sign-On

↓

OpenID Connect
```

---

# Configure OIDC

Enter the following values.

| Setting | Description |
|----------|-------------|
| Authority URL | Authentik Base URL |
| Client ID | Generated by Authentik |
| Client Secret | Generated by Authentik |
| Metadata URL | Discovery Endpoint |
| Redirect URI | Bitwarden Callback URL |

---

# Example Configuration

| Parameter | Example |
|-----------|----------|
| Authority URL | https://auth.company.com/application/o/bitwarden/ |
| Metadata URL | https://auth.company.com/application/o/bitwarden/.well-known/openid-configuration |
| Redirect URI | https://bitwarden.company.com/identity/connect/oidc-signin |

---

# OIDC Discovery

Instead of manually entering every endpoint, Bitwarden downloads them automatically.

Discovery provides

- Authorization Endpoint
- Token Endpoint
- JWKS Endpoint
- UserInfo Endpoint
- Logout Endpoint

---

# OIDC Discovery Process

```mermaid
sequenceDiagram

participant BW as Bitwarden
participant AK as Authentik

BW->>AK: Request Discovery Document

AK-->>BW: OpenID Configuration

BW->>AK: Request JWKS

AK-->>BW: Public Signing Keys

Note over BW: Ready for Authentication
```

---

# OpenID Connect Endpoints

| Endpoint | Purpose |
|-----------|----------|
| Authorization Endpoint | User Login |
| Token Endpoint | Exchange Authorization Code |
| UserInfo Endpoint | Retrieve User Details |
| JWKS Endpoint | Verify JWT Signature |
| Discovery Endpoint | Auto Configuration |

---

# Authorization Code Flow

```mermaid
flowchart LR

A["User"]

B["Bitwarden"]

C["Authorization Code"]

D["Authentik"]

E["JWT Tokens"]

A --> B

B --> D

D --> C

C --> B

B --> E
```

---

# Why Use Authorization Code Flow?

Advantages

- Tokens are never exposed in browser URLs.
- Supports server-side applications.
- More secure than Implicit Flow.
- Industry standard for enterprise authentication.
- Recommended by OAuth 2.1.

---

# Configuration Summary

| Component | Purpose |
|------------|----------|
| Authentik | Identity Provider |
| OIDC Provider | Authentication |
| Bitwarden | OIDC Client |
| JWT | Identity Token |
| PostgreSQL | Secure Storage |

---

# Result

After completing these steps:

- Authentik becomes the authentication provider.
- Bitwarden delegates authentication to Authentik.
- Users authenticate once using SSO.
- Bitwarden validates the JWT before granting access.
- Passwords are never shared directly with Bitwarden.

  # 10. User Groups and Collection Mapping

Managing permissions through groups simplifies administration and ensures users receive appropriate access automatically.

Instead of assigning permissions individually, users are added to groups in Authentik. Those groups are then mapped to Bitwarden Collections.

---

# Example Organization Structure

```text
Engineering
│
├── Backend
├── Frontend
├── DevOps
└── Security
```

---

# Group Mapping Flow

```mermaid
flowchart LR

A["Authentik Group"]
B["JWT Claims"]
C["Bitwarden"]
D["Collection Mapping"]

A --> B
B --> C
C --> D
```

---

# Example Mapping

| Authentik Group | Bitwarden Collection |
|-----------------|----------------------|
| Engineering | Engineering Vault |
| Backend | Backend Secrets |
| Frontend | Frontend Secrets |
| DevOps | Infrastructure Secrets |
| Security | Security Vault |

---

# Why Group Mapping?

Benefits include:

- Automatic permission assignment
- Simplified onboarding
- Simplified offboarding
- Centralized authorization
- Reduced manual administration

---

# Multi-Factor Authentication

Authentication security should be enforced by Authentik rather than Bitwarden.

This provides one centralized MFA policy for all integrated applications.

Supported authentication methods include:

- Time-based One-Time Password (TOTP)
- Authenticator Applications
- WebAuthn
- Hardware Security Keys

---

# MFA Flow

```mermaid
flowchart TD

A["User Login"]
B["Username & Password"]
C["MFA Challenge"]
D["Authentik"]
E["JWT Issued"]

A --> B
B --> C
C --> D
D --> E
```

---

# Benefits of Centralized MFA

- One MFA configuration
- Consistent security policy
- Easier user management
- Reduced administrative overhead

---

# Bitwarden Send

Bitwarden Send provides temporary encrypted sharing of secrets without exposing them through messaging platforms.

Typical use cases include:

- API Keys
- Temporary passwords
- Database credentials
- Configuration files
- Certificates

---

# Bitwarden Send Workflow

```mermaid
sequenceDiagram

participant UserA
participant Bitwarden
participant UserB

UserA->>Bitwarden: Create Secure Send

Bitwarden-->>UserA: Generate Secure Link

UserA->>UserB: Share Link

UserB->>Bitwarden: Open Link

Bitwarden-->>UserB: Display Secret

Note over Bitwarden: Secret expires or is deleted
```

---

# Secret Lifecycle

```mermaid
flowchart TD

A["Create Secret"]
B["Encrypt Secret"]
C["Store Securely"]
D["Generate Share Link"]
E["Share Link"]
F["Recipient Access"]
G["Expire or Delete"]

A --> B
B --> C
C --> D
D --> E
E --> F
F --> G
```

---

# Security Considerations

The system separates authentication, authorization, and secret storage into independent layers.

| Layer | Responsibility |
|---------|----------------|
| Authentication | Authentik |
| Authorization | Bitwarden Collections |
| Encryption | Bitwarden |
| Identity | JWT |
| Transport | HTTPS |
| Multi-Factor Authentication | Authentik |

---

# Common Failure Scenarios

| Scenario | Possible Cause | Resolution |
|-----------|----------------|------------|
| Login Loop | Incorrect Redirect URI | Verify Redirect URI |
| Invalid Client | Incorrect Client ID | Verify OIDC Provider |
| Invalid Token | Incorrect Issuer | Verify Issuer URL |
| Access Denied | Missing Group Mapping | Verify User Groups |
| Expired Token | Session Timeout | Authenticate Again |
| Signature Validation Failed | Incorrect JWKS | Verify JWKS Endpoint |

---

# Verification Checklist

After completing the integration, verify the following:

- Authentik login page appears.
- User authentication succeeds.
- JWT token is issued.
- Bitwarden validates the token.
- Vault loads successfully.
- Group mappings are applied correctly.
- Collections are accessible.
- Bitwarden Send creates secure links.
- MFA is enforced.
- Logout functions correctly.

---

# End-to-End Integration Flow

```mermaid
flowchart TD

A["User Opens Bitwarden"]
B["Redirect to Authentik"]
C["Authenticate + MFA"]
D["JWT Issued"]
E["Bitwarden Validates JWT"]
F["Load Collections"]
G["Access Vault"]
H["Share Secret Using Bitwarden Send"]

A --> B
B --> C
C --> D
D --> E
E --> F
F --> G
G --> H
```

---

# Implementation Outcome

After successful integration, the organization gains:

- Single Sign-On (SSO)
- Centralized Authentication
- Centralized Multi-Factor Authentication
- Secure Password Management
- Secure Secret Sharing
- Automatic Group-Based Authorization
- Simplified User Onboarding
- Simplified User Offboarding
- Improved Operational Security
- Scalable Identity Management

The next section focuses on production security, monitoring, disaster recovery, testing, rollout strategy, and future enhancements.

# 11. Security Architecture

Security is the primary objective of this integration.

The architecture intentionally separates authentication, authorization, and secret storage into independent layers. This separation minimizes the impact of a compromise in any single component.

---

# Security Architecture

```mermaid
flowchart LR

U["User"]
A["Authentik"]
B["Bitwarden"]
D["Encrypted Vault"]

U -->|Authenticate| A
A -->|Signed JWT| B
B -->|Encrypted Data| D
```

---

# Trust Boundary

```mermaid
flowchart TD

subgraph Trusted_Network
A["Authentik"]
B["Bitwarden"]
C["PostgreSQL"]
end

I["Internet"]

I --> A
I --> B
B --> C
```

The Internet is considered an untrusted network.

Only HTTPS traffic should be accepted.

JWT tokens issued by Authentik are digitally signed before being transmitted to Bitwarden.

---

# Authentication vs Authorization

Authentication determines **who the user is**.

Authorization determines **what the authenticated user can access**.

| Authentication | Authorization |
|---------------|---------------|
| Managed by Authentik | Managed by Bitwarden |
| Username | Collections |
| Password | Roles |
| MFA | Vault Permissions |
| JWT Token | Access Control |

---

# JWT Validation

Every JWT received by Bitwarden should pass multiple validation checks before granting access.

```mermaid
flowchart TD

A["Receive JWT"]
B["Verify Signature"]
C["Verify Issuer"]
D["Verify Audience"]
E["Verify Expiration"]
F["Verify Nonce"]
G["Grant Access"]

A --> B
B --> C
C --> D
D --> E
E --> F
F --> G
```

Bitwarden validates:

- JWT Signature
- Issuer
- Audience
- Expiration
- Nonce

If any validation fails, authentication is rejected.

---

# Encryption Model

```mermaid
flowchart TD

A["Master Password"]
B["Vault Key"]
C["AES-256 Encryption"]
D["Encrypted Vault"]
E["PostgreSQL"]

A --> B
B --> C
C --> D
D --> E
```

Only encrypted vault data is stored in the database.

Neither PostgreSQL nor Authentik has access to plaintext secrets.

---

# Security Best Practices

Recommended production configuration:

- HTTPS only
- TLS 1.2 or higher
- Enable Multi-Factor Authentication
- Strong password policies
- Session timeout
- Automatic logout
- Audit logging
- Least Privilege Access
- Role-Based Access Control
- Regular backups

---

# Threat Model

| Threat | Mitigation |
|---------|------------|
| Password Theft | MFA |
| Database Leak | Vault Encryption |
| Session Hijacking | HTTPS + Short Token Lifetime |
| Token Forgery | JWT Signature Validation |
| Insider Threat | Collections + RBAC |
| Credential Sharing | Bitwarden Send |

---

# Logging and Monitoring

Both Bitwarden and Authentik should generate logs for auditing and troubleshooting.

Important events include:

- Successful logins
- Failed logins
- MFA failures
- Token validation failures
- User creation
- User deletion
- Vault access
- Secret sharing events

---

# Monitoring Architecture

```mermaid
flowchart LR

A["Bitwarden"]
B["Authentik"]
C["Logs"]
D["Prometheus"]
E["Grafana"]
F["Alertmanager"]

A --> C
B --> C
C --> D
D --> E
D --> F
```

Recommended metrics:

- Login success rate
- Failed login attempts
- Active sessions
- Vault access count
- Token validation failures
- CPU usage
- Memory usage
- Database latency

---

# Backup Strategy

The following components should be backed up regularly.

| Component | Frequency |
|------------|-----------|
| PostgreSQL Database | Daily |
| Bitwarden Configuration | Weekly |
| Authentik Configuration | Weekly |
| Complete Backup | Weekly |

---

# Disaster Recovery

Recovery process:

```mermaid
flowchart TD

A["Failure"]
B["Restore Database"]
C["Restore Configuration"]
D["Start Services"]
E["Validate Authentication"]
F["Production Ready"]

A --> B
B --> C
C --> D
D --> E
E --> F
```

Recovery validation should verify:

- User login
- Vault access
- SSO functionality
- MFA
- Bitwarden Send

---

# Testing Strategy

Testing should be performed before production deployment.

---

## Functional Testing

Verify:

- Login
- Logout
- MFA
- Vault Access
- Password Search
- Secret Sharing
- User Groups
- Collections

---

## Integration Testing

Verify:

- OIDC Discovery
- Redirect Flow
- Authorization Code Exchange
- JWT Validation
- Session Creation

---

## Security Testing

Verify:

- Invalid JWT
- Expired JWT
- Invalid Redirect URI
- Session Timeout
- Replay Protection

---

## Performance Testing

Measure:

- Login latency
- Token validation time
- Vault loading time
- Concurrent user logins
- Database response time

---

# Test Flow

```mermaid
flowchart TD

A["Deploy"]
B["Login Test"]
C["Vault Test"]
D["Secret Sharing Test"]
E["Security Test"]
F["Performance Test"]
G["Production Approval"]

A --> B
B --> C
C --> D
D --> E
E --> F
F --> G
```

---

# Rollout Plan

Deployment should be completed in phases.

---

## Phase 1 — Development

- Local deployment
- Initial configuration
- Integration testing

---

## Phase 2 — Internal Testing

- Engineering users
- Bug fixes
- Configuration validation

---

## Phase 3 — Pilot

- Small group of users
- Monitor authentication
- Collect feedback

---

## Phase 4 — Production

- Enable organization-wide SSO
- Enable MFA
- Monitor system health

---

# Rollout Timeline

```mermaid
gantt
    title Rollout Plan
    dateFormat YYYY-MM-DD

    section Development
    Configuration :done, d1, 2026-08-01, 3d
    Testing :d2, after d1, 4d

    section Pilot
    Pilot Users :d3, after d2, 4d

    section Production
    Production Rollout :d4, after d3, 3d
```

---

# Risks and Mitigations

| Risk | Mitigation |
|------|------------|
| Incorrect Redirect URI | Validate OIDC Configuration |
| Incorrect Client Secret | Verify Provider Configuration |
| Expired Certificates | Certificate Monitoring |
| User Lockout | Emergency Administrator Account |
| Database Failure | Automated Backup |
| JWT Validation Failure | Verify JWKS Endpoint |

---

# Future Enhancements

Potential future improvements include:

- SCIM User Provisioning
- Automatic Group Synchronization
- WebAuthn Passkeys
- Passwordless Authentication
- High Availability Deployment
- Kubernetes Deployment
- Disaster Recovery Automation
- Multi-region Backup
- Secret Rotation
- Password Health Reports

---

# Final Architecture

```mermaid
flowchart LR

U["Engineer"]
BR["Browser"]
RP["Reverse Proxy"]
BW["Bitwarden"]
AK["Authentik"]
DB["PostgreSQL"]
V["Vault"]
S["Bitwarden Send"]

U --> BR
BR --> RP
RP --> BW
RP --> AK
BW <-->|OIDC| AK
BW --> DB
BW --> V
BW --> S
```

---

# Conclusion

Integrating **Bitwarden** with **Authentik** using **OpenID Connect (OIDC)** provides a centralized, scalable, and secure identity management solution.

This architecture offers:

- Single Sign-On (SSO)
- Centralized Authentication
- Centralized Multi-Factor Authentication
- Secure Password Management
- Secure Secret Sharing with Bitwarden Send
- Group-Based Authorization
- Simplified User Onboarding
- Simplified User Offboarding
- Improved Operational Security
- Scalable Identity Infrastructure

By separating authentication from secret management, the organization follows modern identity management principles while maintaining a secure and maintainable architecture.

---

# References

1. Bitwarden Documentation
2. Authentik Documentation
3. OpenID Connect Core Specification
4. OAuth 2.0 Authorization Framework
5. JSON Web Token (RFC 7519)
6. OWASP Authentication Cheat Sheet
7. OWASP Password Storage Cheat Sheet
8. OWASP Transport Layer Security Cheat Sheet
