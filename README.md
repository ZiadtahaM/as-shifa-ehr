# As-Shifa Clinical EHR & Hospital Management System

**Live demo:** https://ziadtaham.github.io/as-shifa-ehr/

A front-end demo of a clinical EHR interface: role-based screens for doctors, nurses, admins, receptionists and patients. Everything runs in the browser with in-memory/localStorage sample data, so there is no backend, no real authentication and no real patient data. The patients, staff and appointments are fictional.

### Demo accounts

| Role | Username | Password | MFA code |
| :--- | :--- | :--- | :--- |
| Doctor | `ahmed` | `1234` | `123456` |
| Nurse | `noura` | `1234` | `123456` |
| Admin | `admin` | `admin` | `123456` |
| Patient | `maryam` | `1234` | not required |

The login screen also has one-click demo buttons, so you can skip typing.

## Visual Preview

<div align="center">
  <img src="docs/images/preview.png" alt="As-Shifa Clinical Health Records (EHR) Interface Preview" width="100%" style="border-radius: 10px; box-shadow: 0 10px 30px rgba(0,0,0,0.15);" />
</div>


A front-end EHR and hospital administration demo: role-based screens for five staff/patient roles, a simulated MFA step, and append-only clinical record history kept in the browser.

```mermaid
graph TD
    User[Medical Staff / Patient] --> Auth[MFA & RBAC Gatekeeper]
    Auth -->|Doctor| ClinDoc[Clinical Diagnostic & Prescription Engine]
    Auth -->|Nurse| VitalTriage[Patient Vitals & Care Plan]
    Auth -->|Admin| AuditSystem[User Management & Access Audits]
    Auth -->|Receptionist| ApptSchedule[Appointment & Scheduling Desk]
    Auth -->|Patient| Portal[Patient Health Summary & Prescriptions]
    ClinDoc --> VerStore[(Versioned Medical Record Store)]
```

## Core Architecture

As-Shifa (الشفا) is engineered to solve clinical workflow coordination and regulatory data privacy requirements. The system enforces strict role-based authorization across five operational roles and maintains an append-only audit trail for medical diagnoses.

### Role-Based Access Control (RBAC) Matrix

| Feature / Resource | Doctor | Nurse | Admin | Receptionist | Patient |
| :--- | :---: | :---: | :---: | :---: | :---: |
| View Patient Health Records | Yes | Yes | Yes | No | Self Only |
| Update Medical Diagnoses | Yes | No | Yes | No | No |
| Schedule & Manage Appointments | Yes | No | Yes | Yes | Self Only |
| View & Issue Prescriptions | Yes | Yes | Yes | No | Self Only |
| User Administration & Audit Log | No | No | Yes | No | No |

### Key Capabilities

- **Simulated MFA step**: a one-time-code screen for clinical staff with a session countdown. The code is fixed and shown on screen; it is a UI flow, not real authentication.
- **Record versioning (in-browser)**: editing a diagnosis appends a version entry with the physician name, timestamp and notes. The history is append-only in the UI and stored in localStorage, so it resets when browser storage is cleared.
- **Prescription Tracking**: Active pharmacological schedule management linking patient identifiers with dosage frequencies and administration guidelines.
- **Scheduling screens**: pending and confirmed appointments across clinical staff, from the sample dataset.

## Technology Stack

- **Frontend**: Semantic HTML5, CSS3 with responsive clinical design tokens
- **Logic**: Vanilla ES6 JavaScript (zero external dependencies)
- **Deployment**: Configured for static hosting on Vercel, Netlify, or Edge CDNs

## Local Execution

Open `index.html` directly in any web browser, or serve via a static web server:

```bash
npx serve .
```
