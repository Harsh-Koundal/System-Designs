# Device Restriction System Design

![Device Restriction System Design](./Images/Device_Restriction_System_Design.png)

## 1. Overview

This document describes a device-restriction and session-management design for an application that allows users to sign in from a limited number of devices.

The design uses:

- **Client devices** such as laptops, mobile phones, tablets, and smart TVs.
- An **API Gateway / Load Balancer** to route incoming requests to the backend.
- An **Auth Service** responsible for authentication, device management, session management, and logout handling.
- **Redis** as a cache and active-session store.
- **PostgreSQL** as the persistent database for users, devices, sessions, and audit logs.

The illustrated login flow checks the user's credentials, identifies the device, checks active sessions in Redis, applies the device limit, creates a new session, and returns a response with an HTTP-only cookie.

The flow diagram shows a limit of two active sessions per user. When the user already has two or more active sessions, the oldest session is revoked before the new session is created.

> The diagram specifies the high-level components and flow. Exact API paths, database columns, cookie attributes, token format, and Redis key expiration policies are implementation decisions and are not specified in the diagram.

## 2. Architecture at a glance

```text
Client Devices
      |
      | Login request (with device information)
      v
API Gateway / Load Balancer
      |
      v
Auth Service
  |-- Authentication Logic
  |-- Device Management
  |-- Session Management
  |-- Logout Handling
      |
      +---------------------> Redis (Cache + Session Store)
      |                         - Active sessions per user
      |                         - Device count
      |                         - TTL-based expiration
      |
      +---------------------> PostgreSQL (Persistent DB)
                                - Users
                                - Devices
                                - Sessions
                                - Audit logs
```

The Auth Service is the central application component. It coordinates credential verification, device-limit enforcement, session creation, and session revocation.

Redis supports fast access to active-session information and automatic expiration through TTL. PostgreSQL stores the persistent application records.

## 3. Main components

### 3.1 Client devices

The design identifies four client-device categories:

- Laptop
- Mobile
- Tablet
- Smart TV

A login request includes device information along with the user's login credentials.

The diagram does not define a device-identification standard. The implementation must decide how to generate and maintain a stable device identifier and what metadata to collect for each device.

### 3.2 API Gateway / Load Balancer

The API Gateway / Load Balancer receives login requests from client devices and routes them to the backend Auth Service.

Responsibilities shown or implied by its position in the architecture:

1. Accept incoming client requests.
2. Route requests to the backend service.
3. Distribute requests across available backend instances when deployed with multiple instances.

Authentication and device-limit decisions are handled by the Auth Service, not by the gateway in the illustrated design.

### 3.3 Auth Service

The Auth Service contains four logical responsibilities.

#### Authentication Logic

- Receives the submitted credentials.
- Verifies the user's credentials.
- The login flow specifically shows password verification using a hash comparison.

#### Device Management

- Checks the device associated with the login request.
- Determines whether the device already exists.
- Updates `lastActiveAt` when the device already exists, as shown in the flow.

The diagram does not specify the exact device-registration behavior for a previously unseen device.

#### Session Management

- Checks active sessions for the user in Redis.
- Creates a new session.
- Stores session information in Redis.
- Applies a session TTL (the diagram gives 24 hours as an example).

#### Logout Handling

- Handles logout requests.
- Revokes the session and clears the session state.

The diagram labels the logout operation as “Logout and clear session”; it does not show a separate logout sequence or endpoint.

### 3.4 Redis — cache and session store

Redis stores the active-session information used by the login flow. The diagram also identifies the device count as tracked data and indicates TTL-based automatic expiration.

The Redis data structures shown are:

| Data structure | Key pattern | Purpose |
|---|---|---|
| User sessions | `user:{userId}:sessions` | Set of session IDs belonging to a user |
| Session data | `session:{sessionId}` | Hash containing session details |
| Device info | `device:{deviceId}` | Hash containing device details |

The diagram gives the following example fields:

**User sessions (Set)**

```text
user:{userId}:sessions
    -> {sessionId1, sessionId2}
```

**Session data (Hash)**

```text
session:{sessionId}
    -> {userId, deviceId, expiresAt}
```

**Device info (Hash)**

```text
device:{deviceId}
    -> {userId, deviceName, ...}
```

The exact field names beyond those shown in the diagram are not prescribed.

Redis is used for fast active-session checks and session operations. TTL is used to expire session data automatically. The application should keep the user-session set consistent when sessions expire or are revoked.

### 3.5 PostgreSQL — persistent database

PostgreSQL is shown as the persistent data store for:

- Users
- Devices
- Sessions
- Audit logs

Redis supports fast session access, while PostgreSQL provides persistent records. The diagram does not define table names, relationships, indexes, or the exact synchronization policy between Redis and PostgreSQL.

## 4. Device restriction policy

The login flow shows a maximum of **two active sessions per user**.

The policy in the diagram is:

1. Verify the user's credentials.
2. Check the device.
3. Retrieve the user's active sessions from Redis.
4. If the active-session count is two or more, log out the oldest session.
5. Create a new session.
6. Return the response.

The diagram's decision is written as:

```text
If count >= 2
    Logout oldest session
```

This means that when the user is already at the limit, the oldest active session is revoked to make room for the new session.

The limit is shown as two in this design. If the product requires a configurable limit, that should be introduced as an application configuration or policy rather than hard-coded into the flow.

## 5. Redis data structures

### 5.1 User sessions set

**Key**

```text
user:{userId}:sessions
```

**Type:** Set

Stores the session IDs associated with a user.

Example:

```text
SADD user:123:sessions session-a session-b
```

The set allows the application to retrieve the sessions associated with a user and determine the number of session IDs currently recorded.

### 5.2 Session data hash

**Key**

```text
session:{sessionId}
```

**Type:** Hash

Example fields from the diagram:

```text
HSET session:session-a \
  userId 123 \
  deviceId device-1 \
  expiresAt 1790000000
```

The session data is used to associate a session with its user and device and to record its expiration time.

### 5.3 Device information hash

**Key**

```text
device:{deviceId}
```

**Type:** Hash

Example fields from the diagram:

```text
HSET device:device-1 \
  userId 123 \
  deviceName Laptop
```

The diagram shows device information stored separately from session information.

### 5.4 TTL and expiration

The flow shows a TTL being set when a new session is created, with **24 hours** given as an example.

A TTL should be applied to the session record in Redis. The user-session set must also be maintained so that expired or revoked session IDs do not cause the active-session count to become inaccurate.

The diagram does not specify whether the TTL is sliding or fixed. That behavior should be selected and documented as part of the implementation.

## 6. End-to-end login flow

The following sequence follows the flow shown in the system-design diagram.

### 6.1 Receive login request

The client sends a login request containing:

- Email
- Device information

The API Gateway / Load Balancer routes the request to the Auth Service.

### 6.2 Verify credentials

The Auth Service:

1. Reads the submitted credentials.
2. Finds the corresponding user.
3. Compares the submitted password against the stored password hash.
4. Continues only after successful verification.

The diagram shows password hash comparison as the credential-verification mechanism.

### 6.3 Check device

The Device Management component checks whether the device already exists.

If the device exists, the flow shows updating its `lastActiveAt` value.

The exact behavior for an unknown device is not specified in the diagram and must be defined by the implementation.

### 6.4 Check active sessions in Redis

The Session Management component retrieves the user's active sessions from Redis using:

```text
user:{userId}:sessions
```

It determines the current session count before creating the new session.

### 6.5 Enforce the device/session limit

The diagram uses the condition:

```text
count >= 2
```

When the condition is true, the oldest session is logged out.

The diagram represents this operation as:

```text
await sessions[0].deleteOne()
```

The comment in the diagram describes this as revoking the session and removing it from Redis.

The implementation must ensure that the selected session is actually the oldest. A Redis Set is unordered, so the set alone cannot establish session age. The implementation needs an ordering source, such as timestamps in session records or another ordered index. This is an implementation consideration, not a data structure specified by the diagram.

### 6.6 Create a new session

After the limit check, the Auth Service:

1. Generates a session ID.
2. Stores the session in Redis.
3. Adds the session ID to the user's session set.
4. Sets the session TTL (24 hours is the example shown).

### 6.7 Return response

The Auth Service returns the login response and sets an HTTP-only cookie containing the session token, as shown in the diagram.

The diagram does not specify the cookie name, `SameSite` setting, `Secure` setting, domain, path, or whether the cookie value is an opaque session ID or a signed token. These should be defined in the implementation's security requirements.

## 7. Logout flow

The Auth Service includes a Logout Handling component.

The diagram describes its responsibility as:

```text
Logout and clear session
```

The login restriction flow also shows the oldest session being revoked and removed from Redis when the user has reached the session limit.

At a minimum, session revocation should make the session unusable and remove its active-session references from Redis. The persistent session record and audit-log behavior should follow the application's retention requirements.

A dedicated client-initiated logout sequence is not detailed in the supplied diagram.

## 8. API responsibilities

The supplied diagram identifies login and logout behavior but does not provide concrete HTTP route paths, methods, request schemas, or response bodies.

The following table documents the logical API responsibilities without inventing endpoint contracts:

| Operation | Responsibility |
|---|---|
| Login | Accept credentials and device information; authenticate the user and enforce the active-session limit |
| Logout | Revoke the current session and clear the session state |

Before implementation, define the actual routes, validation rules, status codes, request and response formats, and cookie configuration.

## 9. Persistent data and auditability

PostgreSQL is identified as the persistent database for users, devices, sessions, and audit logs.

A practical implementation should define how Redis session changes are reflected in PostgreSQL, including:

- Session creation
- Session revocation
- Session expiration
- Device activity updates
- Login and logout audit events

The supplied diagram does not define transaction boundaries or whether PostgreSQL writes happen synchronously with Redis operations. Those decisions should be made explicitly so that failures do not leave the two stores inconsistent.

## 10. Error handling and operational considerations

The diagram does not specify error responses. The following are implementation concerns that should be addressed:

| Scenario | Behavior to define |
|---|---|
| Invalid credentials | Reject login without creating a session |
| Missing or invalid device information | Validate and reject the request as appropriate |
| Redis unavailable | Define whether login fails closed or uses another controlled recovery path |
| PostgreSQL unavailable | Define behavior for persistent session and audit writes |
| Session limit reached | Revoke the oldest active session before creating the new one |
| Session already revoked or expired | Reject use of that session |
| Logout called more than once | Make revocation idempotent |
| Redis and PostgreSQL disagree | Define a reconciliation or recovery strategy |

Additional operational considerations:

- Ensure Redis is protected by network controls and authentication.
- Use TLS for connections across untrusted networks.
- Avoid logging passwords, session tokens, or cookie values.
- Keep session expiration and revocation behavior consistent across backend instances.
- Use atomic operations or an appropriate locking/transaction strategy when concurrent logins could exceed the device limit.
- Ensure session cleanup also removes the session ID from the user's session index.
- Record security-relevant login, logout, and revocation events in the audit log.

## 11. Security considerations

The diagram includes password hash verification and an HTTP-only session cookie. The following details should be finalized as part of the implementation:

### Credential handling

- Store passwords using an appropriate password-hashing algorithm.
- Compare submitted passwords against stored hashes.
- Never log plaintext passwords.

### Session handling

- Use high-entropy, unpredictable session identifiers.
- Set an explicit expiration policy.
- Revoke sessions server-side on logout and when enforcing the device limit.
- Validate the session on protected requests.
- Avoid exposing session identifiers in URLs or logs.

### Cookie handling

The diagram specifies an HTTP-only cookie. The implementation should also decide and configure:

- `Secure` for HTTPS-only transmission.
- `SameSite` according to the application's cross-site requirements.
- An appropriate cookie `Path`, `Domain`, and expiration.
- CSRF protection where required by the chosen cookie and request architecture.

These are security recommendations for implementation; the diagram itself only explicitly identifies the HTTP-only cookie.

## 12. Testing strategy

Suggested tests based on the depicted flow:

### Authentication

- Log in with valid credentials.
- Reject invalid credentials.
- Verify password hash comparison behavior.
- Verify that failed authentication does not create a session.

### Device management

- Log in from a known device.
- Verify that `lastActiveAt` is updated for an existing device.
- Test the behavior selected for a previously unseen device.
- Test supported client device categories: laptop, mobile, tablet, and smart TV.

### Session restriction

- Log in when the user has no active sessions.
- Log in when the user has one active session.
- Log in when the user already has two active sessions.
- Verify that the oldest session is revoked when the count is at least two.
- Verify that the new session is created after the old session is revoked.
- Verify that concurrent login requests cannot leave the user above the configured limit.

### Redis and persistence

- Verify the user-session set contents.
- Verify session hash fields.
- Verify device hash fields.
- Verify session TTL.
- Verify that expiration and revocation clean up the user-session index.
- Verify the expected PostgreSQL records and audit events.
- Test Redis and PostgreSQL connection failures.

### Logout

- Log out an active session.
- Verify that the session can no longer be used.
- Verify that Redis session references are cleared.
- Verify that repeated logout requests are handled safely.

## 13. Limitations and design decisions still required

The supplied diagram provides the high-level architecture and the main login restriction flow. It does not specify several details required for a production implementation:

1. **Device identity:** how a device ID is generated, persisted, and protected against spoofing.
2. **Meaning of the limit:** the flow enforces a maximum of two active sessions per user; it does not distinguish a physical-device limit from a session limit.
3. **Oldest-session ordering:** the Redis Set shown is unordered, so another mechanism is needed to reliably identify the oldest session.
4. **Concurrent logins:** the limit check, old-session revocation, and new-session creation must be coordinated atomically or safely serialized.
5. **Redis/PostgreSQL consistency:** the diagram does not define write ordering, transactions, retries, or reconciliation.
6. **Session expiration cleanup:** the diagram shows TTL but does not specify how expired IDs are removed from the user-session set.
7. **Cookie configuration:** only the HTTP-only property is specified.
8. **API contracts:** endpoint paths, request schemas, response schemas, and status codes are not shown.
9. **Logout details:** the dedicated logout request and its exact sequence are not shown.

These decisions should be resolved before treating the diagram as a complete implementation specification.

## 14. Recommended implementation sequence

1. Define the device identity and device metadata contract.
2. Define the PostgreSQL schema for users, devices, sessions, and audit logs.
3. Configure Redis and the Redis connection.
4. Define the Redis key patterns and session expiration behavior.
5. Implement the Auth Service credential-verification logic.
6. Implement device lookup and `lastActiveAt` updates.
7. Implement active-session lookup and the two-session restriction.
8. Implement reliable oldest-session selection and revocation.
9. Implement new-session creation and TTL handling.
10. Return the session using the configured HTTP-only cookie.
11. Implement logout and session cleanup.
12. Add concurrency, persistence, expiration, and security tests.
13. Add operational logging and monitoring without exposing credentials or tokens.

## 15. Summary

The Device Restriction System allows a user to authenticate from supported client devices while limiting the number of active sessions.

The API Gateway / Load Balancer routes login requests to the Auth Service. The Auth Service verifies credentials, checks device information, retrieves active sessions from Redis, and enforces the limit of two active sessions per user. If the user is already at the limit, the oldest session is revoked before a new session is created. The new session is stored in Redis with a TTL, and the response includes an HTTP-only cookie.

Redis provides fast session and device lookups, while PostgreSQL stores persistent user, device, session, and audit-log data.

**Key principle:** enforce the session limit on the server side, and make session creation, revocation, expiration, and cleanup consistent across Redis and PostgreSQL.
