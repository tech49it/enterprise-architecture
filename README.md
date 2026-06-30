# Enterprise Architecture

![Google Cloud](https://img.shields.io/badge/Google_Cloud-4285F4?style=flat-square&logo=googlecloud&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-F57C00?style=flat-square&logo=firebase&logoColor=white)
![Multi-Tenant](https://img.shields.io/badge/Multi--Tenant-0D47A1?style=flat-square&logoColor=white)
![RBAC](https://img.shields.io/badge/RBAC-1565C0?style=flat-square&logoColor=white)
![Cloud Functions](https://img.shields.io/badge/Cloud_Functions-1976D2?style=flat-square&logoColor=white)
![REST APIs](https://img.shields.io/badge/REST_APIs-0A66C2?style=flat-square&logoColor=white)
![BigQuery](https://img.shields.io/badge/BigQuery-283593?style=flat-square&logoColor=white)

**Cloud-Native SaaS · Multi-Tenant Design · Security Architecture · API Integration · System of Systems**

---

## Executive Summary

Enterprise architecture, in the context of a cloud-native SaaS platform, is not a synonym for cloud infrastructure design. It is the discipline of ensuring that every system boundary, every data flow, every security enforcement point, every integration contract, and every scalability constraint is deliberately designed — and that the sum of those decisions produces a coherent, governable, extensible platform rather than an accretion of tactical choices.

This repository documents the enterprise architecture of Atrium — a multi-tenant SaaS platform for luxury residential property operations. The architecture addresses five domains simultaneously: **multi-tenancy** (how dozens of properties share infrastructure without data leakage), **security** (how authentication, authorization, and data access are enforced at every layer), **integration** (how the platform connects to external systems without tight coupling), **scalability** (how the architecture evolves as tenant count and data volume grow), and **observability** (how the platform's operational health is monitored and acted upon). These are not independent concerns. They are architectural forces that must be balanced together, and this document captures the decisions made and the reasoning behind them.

---

## C4 Level 1 — System Context

```mermaid
C4Context
    title Atrium — System Context Diagram

    Person(ops_staff, "Operations Staff", "Valet attendants, front desk, managers, supervisors operating on-site at a residential property")
    Person(residents, "Residents & Guests", "Residents submitting service requests, tracking request status, and engaging with property services")
    Person(executives, "Executives & GMs", "General managers and property leadership consuming operational KPIs and performance reports")

    System(atrium, "Atrium Platform", "Multi-tenant enterprise SaaS for luxury residential property operations. Manages valet, front desk, service recovery, workforce, EV charging, parking, car wash, and damage claims.")

    System_Ext(email_provider, "Email Provider", "Transactional email delivery for resident notifications and staff alerts")
    System_Ext(sms_gateway, "SMS Gateway", "SMS delivery for time-sensitive resident and staff notifications")
    System_Ext(ev_hardware, "EV Charging Hardware", "On-property EV charger hardware with manufacturer API for session control and telemetry")
    System_Ext(vendor_systems, "Vendor & Contractor Systems", "External service provider dispatch systems and communication channels")
    System_Ext(pms, "Property Management System", "External property management platform for resident directory and unit data (planned integration)")

    Rel(ops_staff, atrium, "Manages operations via", "Command Center — HTTPS/SPA")
    Rel(residents, atrium, "Submits requests and tracks status via", "Resident Portal — HTTPS/SPA")
    Rel(executives, atrium, "Reviews KPIs and performance via", "Command Center Dashboards — HTTPS")

    Rel(atrium, email_provider, "Sends transactional email via", "HTTPS / REST API")
    Rel(atrium, sms_gateway, "Sends SMS notifications via", "HTTPS / REST API")
    Rel(atrium, ev_hardware, "Controls and monitors chargers via", "HTTPS / Manufacturer API")
    Rel(atrium, vendor_systems, "Routes service assignments to", "HTTPS / REST or Email")
    Rel(atrium, pms, "Synchronizes resident data with", "HTTPS / REST API (planned)")
```

---

## C4 Level 2 — Container Diagram

```mermaid
C4Container
    title Atrium — Container Diagram

    Person(ops_staff, "Operations Staff")
    Person(residents, "Residents & Guests")

    System_Boundary(atrium, "Atrium Platform") {

        Container(cc, "Command Center", "React / TypeScript / SPA", "Web application for operations staff: request management, valet dispatch, workforce scheduling, reporting dashboards. Deployed to Firebase Hosting.")

        Container(rp, "Resident Portal", "React / TypeScript / SPA", "Web application for residents: service request submission, status tracking, EV session monitoring, amenity booking. Deployed to Firebase Hosting.")

        Container(auth, "Firebase Authentication", "Firebase / Google Identity Platform", "Manages user identity, issues JWTs, supports custom claim injection for multi-tenant RBAC. Single identity provider for both client applications.")

        Container(api, "Cloud Functions API", "Cloud Functions v2 / Node.js / TypeScript", "All business logic runs server-side as callable Cloud Functions. No direct client-to-database writes for operational mutations. Enforces tenant scoping, validates permissions, orchestrates workflows.")

        Container(fs, "Firestore", "Cloud Firestore / NoSQL Document Store", "Operational data store. Real-time sync to client applications. Organized under /locations/{locationId}/ for tenant isolation. Security Rules provide authoritative access enforcement.")

        Container(bq, "BigQuery", "Google BigQuery / Columnar Warehouse", "Analytical data warehouse. Fed by Firestore change stream listeners. Hosts star schema dimensional model, KPI aggregations, and executive dashboards.")

        Container(cs, "Cloud Storage", "Google Cloud Storage", "Binary object store for damage claim photos, exported reports, and media uploaded through the applications.")

        Container(nd, "Notification Dispatcher", "Cloud Functions v2 / TypeScript", "Resolves per-location notification provider configuration and dispatches multi-channel notifications: email, SMS, and FCM push. Provider abstraction layer prevents tight coupling to any single vendor.")

        Container(fcm, "Firebase Cloud Messaging", "FCM / Google", "Push notification delivery to resident portal PWA and future native mobile clients.")
    }

    System_Ext(email_provider, "Email Provider")
    System_Ext(sms_gateway, "SMS Gateway")
    System_Ext(ev_hardware, "EV Hardware APIs")
    System_Ext(vendor_systems, "Vendor Systems")

    Rel(ops_staff, cc, "Uses", "HTTPS")
    Rel(residents, rp, "Uses", "HTTPS")
    Rel(cc, auth, "Authenticates via", "Firebase SDK")
    Rel(rp, auth, "Authenticates via", "Firebase SDK")
    Rel(cc, api, "Calls", "HTTPS / Firebase Callable Functions")
    Rel(rp, api, "Calls", "HTTPS / Firebase Callable Functions")
    Rel(api, fs, "Reads and writes", "Firestore SDK / Admin")
    Rel(api, bq, "Streams events to", "BigQuery Storage Write API")
    Rel(api, cs, "Reads and writes", "Cloud Storage SDK / Admin")
    Rel(api, nd, "Triggers", "Internal function invocation")
    Rel(nd, email_provider, "Sends via", "HTTPS / REST API")
    Rel(nd, sms_gateway, "Sends via", "HTTPS / REST API")
    Rel(nd, fcm, "Pushes via", "FCM SDK")
    Rel(api, ev_hardware, "Controls via", "HTTPS / Manufacturer REST API")
    Rel(api, vendor_systems, "Dispatches to", "HTTPS / REST or Email")
    Rel(fs, bq, "Streams changes to", "Cloud Functions Firestore Triggers")
```

---

## Multi-Tenant Isolation Model

Atrium implements logical multi-tenancy at the Firestore data layer. All tenant data is namespaced under a `/locations/{locationId}/` root collection path, where `locationId` is the immutable identifier for a property (tenant). No cross-tenant data access is possible under normal operation; every read and write path includes the `locationId` as a required path segment enforced at both the API layer (Cloud Functions) and the database layer (Firestore Security Rules).

### Firestore Collection Structure

```
/locations/{locationId}/
│
├── config/                          # Location-level configuration
│   ├── settings                     # Operational settings, feature flags, SLA thresholds
│   ├── notificationProviders        # Per-location email/SMS provider credentials
│   └── branding                     # Property name, logo, color scheme
│
├── feedback/                        # Service Recovery module
│   └── {ticketId}/
│       ├── (ticket fields)
│       └── timeline/                # Sub-collection: lifecycle events
│           └── {eventId}
│
├── valetRequests/                   # Valet module
│   └── {requestId}
│
├── revenueEvents/                   # Billing and revenue events
│   └── {eventId}
│
├── shifts/                          # Workforce module
│   └── {shiftId}/
│       └── assignments/             # Sub-collection: staff shift assignments
│           └── {assignmentId}
│
├── parkingSpaces/                   # Parking module
│   └── {spaceId}
│
├── evChargers/                      # EV Charging module
│   └── {chargerId}/
│       └── sessions/                # Sub-collection: charging sessions
│           └── {sessionId}
│
├── carWashAppointments/             # Car Wash module
│   └── {appointmentId}
│
├── damageClaims/                    # Damage Claims module
│   └── {claimId}/
│       └── evidence/                # Sub-collection: photo evidence records
│           └── {evidenceId}
│
├── vendors/                         # Vendor registry for this location
│   └── {vendorId}
│
├── staff/                           # Staff directory for this location
│   └── {staffId}
│
└── units/                           # Residential unit registry
    └── {unitId}
```

### Tenant Isolation Guarantees

- Every Firestore Security Rule references `request.auth.token.locationId` to verify the requesting user belongs to the tenant whose data they are attempting to access.
- Every Cloud Function callable verifies `context.auth.token.locationId` before executing any database operation.
- BigQuery data is partitioned and access-controlled by `property_key`; location-specific service accounts are scoped to their property's data views only.
- Cloud Storage paths follow `gs://{bucket}/locations/{locationId}/` to mirror the Firestore namespace, and IAM conditions enforce path-level access restrictions.

---

## Security Architecture

Atrium implements a two-layer security model. The first layer is client-side permission gating, which controls UI visibility and prevents rendering of UI surfaces the user does not have access to. The second and authoritative layer is server-side enforcement: Firestore Security Rules for direct database reads, and Cloud Functions input validation for all write operations and API calls. The client-side layer is a user experience concern — it must not and does not substitute for server-side enforcement.

### Authentication Model

```
User authenticates via Firebase Authentication
         │
         ▼
Firebase issues JWT (ID Token)
         │
         ▼
Custom Claim Injection (Cloud Function, post-authentication trigger)
    ├── locationId: "loc_abc123"        ← Tenant scoping
    ├── role: "manager"                 ← Role for RBAC
    └── permissions: [                  ← Explicit permission keys
            "feedback.view",
            "feedback.assign",
            "workforce.manage",
            ...
        ]
         │
         ▼
JWT with custom claims presented on every API call and Firestore read
         │
    ┌────┴────┐
    │         │
    ▼         ▼
Firestore   Cloud Functions
Security    (callable)
Rules       validates
(reads)     context.auth
```

### API Security — Callable Functions Only

The Atrium API layer uses Firebase Callable Functions exclusively for all client-initiated mutations. This design decision has three security implications:

1. **No direct REST endpoint exposure.** There are no publicly addressable HTTP endpoints for business logic. All callable functions require a valid Firebase ID token; unauthenticated calls are rejected by the Firebase SDK before the function body executes.
2. **Automatic context injection.** The Firebase SDK extracts and validates the ID token and populates `context.auth` with the decoded claims before the function handler runs. There is no possibility of claim forgery.
3. **Input validation at function entry.** Every callable function validates its input payload against a typed schema before any database operation is performed. Malformed or unexpected payloads are rejected with a structured error response.

### Firestore Security Rules Architecture

Security Rules enforce the following pattern across all collections:

```javascript
// Pattern applied to every collection under /locations/{locationId}/
match /locations/{locationId}/{document=**} {
  allow read: if isAuthenticated()
              && belongsToLocation(locationId)
              && hasPermission('module.view');

  allow write: if false; // All writes via Cloud Functions only
}

function isAuthenticated() {
  return request.auth != null && request.auth.token != null;
}

function belongsToLocation(locationId) {
  return request.auth.token.locationId == locationId;
}

function hasPermission(permKey) {
  return permKey in request.auth.token.permissions;
}
```

Direct client writes are disabled on all operational collections. All mutations flow through Cloud Functions, which operate with Admin SDK privileges and are not subject to Security Rules — but which perform their own permission validation before executing any write.

---

## RBAC Model

### Permission Hierarchy

| Level | Role | Scope | Access Pattern |
|---|---|---|---|
| 0 | **Platform Admin** | All locations | Full read/write across all tenants; platform configuration; location onboarding |
| 1 | **Property Admin** | Single location | Full read/write within their location; user management; configuration |
| 2 | **Department Manager** | Single location, assigned departments | Module-level management; staff assignment; reporting |
| 3 | **Staff Member** | Single location, assigned role | Operational read/write for their active workflows only |
| 4 | **Resident** | Single unit (via Resident Portal) | Self-service: submit requests, view own request status, manage own account |

### Permission Keys

Permission keys are string constants injected as custom claims at authentication time. The UI gates component rendering on these keys; Security Rules and Cloud Functions enforce them server-side.

| Permission Key | Domain | Description |
|---|---|---|
| `feedback.view` | Service Recovery | View all feedback tickets for the location |
| `feedback.assign` | Service Recovery | Assign tickets to staff or vendors |
| `feedback.resolve` | Service Recovery | Mark tickets as resolved and add resolution notes |
| `feedback.admin` | Service Recovery | Configure SLA thresholds, categories, and vendor routing rules |
| `valet.view` | Valet | View valet queue and vehicle status |
| `valet.manage` | Valet | Create, update, and complete valet requests |
| `valet.admin` | Valet | Configure valet settings and staff assignments |
| `workforce.view` | Workforce | View shift schedules |
| `workforce.manage` | Workforce | Create and publish shift schedules; manage staff assignments |
| `workforce.admin` | Workforce | Configure departments, roles, and scheduling rules |
| `ev.view` | EV Charging | View charger status and session data |
| `ev.manage` | EV Charging | Manage sessions and charger configuration |
| `reporting.view` | Analytics | Access operational reports and KPI dashboards |
| `reporting.export` | Analytics | Export report data to CSV or PDF |
| `admin.users` | Administration | Manage staff user accounts and role assignments |
| `admin.config` | Administration | Modify location-level configuration and settings |
| `admin.vendors` | Administration | Manage vendor registry and contact information |

---

## Integration Architecture

### Provider Abstraction Pattern

All external integrations — email, SMS, EV hardware, vendor systems — are accessed through a provider abstraction layer rather than direct API calls from business logic functions. This pattern ensures that:

- Business logic functions call a standardized internal interface (`NotificationDispatcher.send(...)`, `EVAdapter.getChargerStatus(...)`)
- The adapter layer resolves the correct external provider for a given location from the `notificationProviders` configuration document
- Switching providers for a given location requires only a configuration change, not a code change
- Each provider's API credentials are stored in Firestore under the location's configuration, not in application code

**NotificationDispatcher Resolution Flow:**

```
Business Logic Function
        │
        ▼
NotificationDispatcher.send({ locationId, channel, recipient, template, data })
        │
        ▼
Read /locations/{locationId}/config/notificationProviders
        │
        ├── email.provider: "sendgrid"  → SendGrid adapter
        ├── email.provider: "mailgun"   → Mailgun adapter
        ├── sms.provider: "twilio"      → Twilio adapter
        └── push.provider: "fcm"        → FCM adapter (always FCM)
        │
        ▼
Selected adapter formats the payload and calls the provider API
        │
        ▼
Delivery result logged to Cloud Logging
```

### Integration Map

| Integration | Direction | Protocol | Authentication | Purpose |
|---|---|---|---|---|
| **Email Provider** (SendGrid / Mailgun) | Outbound | HTTPS / REST | API Key (per-location config) | Resident acknowledgements, staff notifications, escalation alerts, weekly reports |
| **SMS Gateway** (Twilio) | Outbound | HTTPS / REST | Account SID + Auth Token (per-location config) | Time-sensitive resident alerts, SLA breach notifications |
| **Firebase Cloud Messaging** | Outbound | FCM SDK / HTTPS | Firebase service account | Push notifications to Resident Portal PWA and future native mobile clients |
| **EV Charging Hardware** | Bidirectional | HTTPS / Manufacturer REST API | API Key (per-charger config) | Session initiation/stop, real-time charger status, telemetry ingestion |
| **Vendor Systems** | Outbound | HTTPS / REST or SMTP | Vendor-specific (per-vendor config) | Service ticket assignment dispatch, resolution status callbacks (where supported) |
| **Property Management System** | Bidirectional (planned) | HTTPS / REST | OAuth 2.0 | Resident directory synchronization, unit occupancy status |

---

## GCP Resource Model

| GCP Service | Purpose |
|---|---|
| **Firebase Authentication** | User identity management; JWT issuance; custom claim injection via Auth triggers |
| **Firebase Hosting** | Static SPA delivery for Command Center and Resident Portal; CDN-backed; HTTPS enforced |
| **Cloud Firestore** | Primary operational data store; real-time document sync; security rules enforcement |
| **Cloud Functions v2** | All server-side business logic; API callable layer; ETL triggers; scheduled jobs |
| **Cloud Scheduler** | Cron-based trigger for nightly ETL jobs, scheduled reports, and SLA sweep jobs |
| **BigQuery** | Analytical data warehouse; dimensional model; KPI aggregation; executive reporting |
| **Cloud Storage** | Media and document object store (damage claim photos, report exports, attachments) |
| **Firebase Cloud Messaging** | Push notification delivery to web and mobile clients |
| **Cloud Logging** | Structured log ingestion from all Cloud Functions; audit trail; ETL observability |
| **Cloud Monitoring** | Metrics and alerting on Cloud Function error rates, latency, and invocation counts |
| **Secret Manager** | Secure storage for third-party API credentials (email, SMS, EV hardware keys) |
| **Cloud Build** | CI/CD pipeline for Cloud Functions deployment and SPA build/deploy automation |

---

## Scalability Considerations

Atrium currently implements **logical multi-tenancy** — all properties share the same Firestore instance, Cloud Functions deployment, and BigQuery dataset, with isolation enforced at the data and security layers. This model is appropriate for the current scale and offers significant operational advantages: single deployment, unified monitoring, low operational overhead.

The architecture is designed to transition to **physical multi-tenancy** at the following scale thresholds without requiring a full re-architecture:

| Trigger | Recommended Action |
|---|---|
| Firestore read/write volume exceeds ~1M ops/day per location | Evaluate per-location Firestore database instance (Firestore now supports multiple named databases per project) |
| BigQuery query costs exceed acceptable threshold due to cross-tenant scans | Partition BigQuery datasets by `property_key` and implement dataset-level IAM; evaluate per-tenant datasets for largest properties |
| Cloud Functions cold start latency impacts resident-facing SLA | Migrate resident-critical functions to minimum-instance configuration; evaluate Cloud Run for sustained-traffic modules |
| Tenant count exceeds ~200 active properties | Re-evaluate shared Firestore instance limits; consider per-region Firestore instances for geographic distribution |
| Regulatory requirements demand physical data isolation | Migrate affected tenants to dedicated GCP projects with separate Firestore, Cloud Functions, and BigQuery instances |

The key architectural enabler for this transition is the `locationId` namespace discipline applied consistently at every layer. Because all data and all code paths are already scoped by `locationId`, extracting a tenant to a dedicated physical environment requires infrastructure changes only — not application code changes.

---

## Observability

### Logging Strategy

All Cloud Functions emit structured JSON logs to Cloud Logging with a consistent schema:

```json
{
  "severity": "INFO | WARNING | ERROR",
  "functionName": "string",
  "locationId": "string",
  "operation": "string",
  "documentId": "string (where applicable)",
  "durationMs": "number",
  "outcome": "success | failure | partial",
  "errorCode": "string (on failure)",
  "errorMessage": "string (on failure)"
}
```

Log-level conventions:
- `INFO`: Normal operational events (function invoked, record written, notification sent)
- `WARNING`: Recoverable anomalies (retry attempted, fallback provider used, SLA threshold approaching)
- `ERROR`: Failures requiring attention (third-party API failure, Firestore write failure, invalid payload rejected)

### Planned Alerting Policies

| Alert | Condition | Notification Channel | Severity |
|---|---|---|---|
| Cloud Function error rate elevated | Error rate > 1% of invocations over 5 minutes | PagerDuty / Email | High |
| ETL pipeline failure | Any `stg_*` write function returns ERROR for 3+ consecutive invocations | Email | Medium |
| SLA breach escalation failure | Escalation notification fails to deliver | Email | High |
| Firestore Security Rule denial spike | > 50 permission denials in 10 minutes from a single user | Security alert / Email | Critical |
| BigQuery scheduled query failure | Nightly dimensional refresh job returns non-zero exit | Email | Medium |
| EV hardware API timeout | > 3 consecutive timeout responses from EV charger API | Email | Medium |

---

## Repository Structure

```
enterprise-architecture/
│
├── context/
│   ├── c4-level1-context.md            # System context narrative and diagram
│   ├── c4-level2-containers.md         # Container diagram narrative and diagram
│   └── system-of-systems.md            # How Atrium fits in the broader property tech landscape
│
├── multi-tenancy/
│   ├── isolation-model.md              # Logical vs. physical tenancy; isolation guarantees
│   ├── firestore-collection-design.md  # Full collection structure documentation
│   └── scalability-thresholds.md      # When and how to migrate to physical isolation
│
├── security/
│   ├── authentication-model.md         # Firebase Auth + custom claim injection design
│   ├── security-rules-patterns.md      # Firestore Security Rules architecture and patterns
│   ├── rbac-model.md                   # Full RBAC hierarchy and permission key registry
│   └── api-security.md                 # Callable function model and input validation patterns
│
├── integration/
│   ├── provider-abstraction-pattern.md # Notification dispatcher and EV adapter design
│   ├── integration-map.md              # All external integrations: direction, protocol, auth
│   └── vendor-dispatch-design.md       # Vendor routing and dispatch architecture
│
├── gcp/
│   ├── resource-model.md               # All GCP services in use with purpose
│   ├── iam-design.md                   # Service account structure and IAM bindings
│   └── cost-model.md                   # Resource cost drivers and optimization levers
│
├── observability/
│   ├── logging-strategy.md             # Structured log schema and level conventions
│   ├── alerting-policies.md            # Planned alert definitions and notification routing
│   └── monitoring-dashboard-spec.md    # Cloud Monitoring dashboard specification
│
└── decisions/
    ├── adr-001-callable-functions-only.md      # Why no direct REST endpoints
    ├── adr-002-logical-vs-physical-tenancy.md  # Tenancy model decision and migration path
    ├── adr-003-firestore-security-rules.md     # Why rules are authoritative, not advisory
    ├── adr-004-notification-abstraction.md     # Provider abstraction pattern rationale
    └── adr-005-bigquery-star-schema.md         # Dimensional model vs. flat event log
```

---

## Intellectual Property Notice

No proprietary source code, configuration, or security rule implementations are published in this repository. This repository presents enterprise architecture decisions, system design patterns, and infrastructure models as a professional portfolio artifact. All implementation details are proprietary and not publicly disclosed.

---

## License

**All Rights Reserved.**
