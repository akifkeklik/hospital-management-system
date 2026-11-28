<div align="center">

<img src="frontend/public/icons/icon-192x192.png" alt="Hospital Management System logo" width="84" />

# Hospital Management System — Appointments, Examinations & Administration

**Appointments, examinations and hospital organisation for patients, doctors and administrators.**

[![Build and Test](https://github.com/akifkeklik/hospital-management-system/actions/workflows/build.yml/badge.svg)](https://github.com/akifkeklik/hospital-management-system/actions/workflows/build.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
![Java](https://img.shields.io/badge/Java-17-ED8B00?logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3-6DB33F?logo=spring-boot&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-16-000000?logo=next.js)
![MySQL](https://img.shields.io/badge/MySQL-8-4479A1?logo=mysql&logoColor=white)

[**Live demo**](https://hospital-management-system-rho-flax.vercel.app/) · [Postmortem: why the site went down without a code change (TR)](https://medium.com/@akifkeklik/kod-de%C4%9Fi%C5%9Fmedi%C4%9Fi-halde-site-neden-%C3%A7%C3%B6kt%C3%BC-bir-hastane-randevu-sisteminden-ger%C3%A7ek-dersler-f712205ec386) · [Full reference](docs/REFERENCE.md)

<img src="docs/screenshots/admin-dashboard.png" alt="Admin dashboard with department distribution and daily appointments" width="100%" />

</div>

> **Project:** Hospital Management System, a full-stack portfolio project
> **Developer:** [Akif Keklik](https://github.com/akifkeklik)
> **Live demo:** https://hospital-management-system-rho-flax.vercel.app/
> **Repo:** https://github.com/akifkeklik/hospital-management-system

Hospital Management System is a **Spring Boot 3** API with a **Next.js 16** frontend for three roles: **patients** book appointments and see their history, **doctors** run their daily schedule and record examinations, and **administrators** organise departments, polyclinics, staff and working hours. Bookings are only possible in **free slots inside working hours**, outside the lunch break and never on a doctor's **approved leave**. Every endpoint is protected by **JWT**, **role checks** and **ownership rules**, and an optional **Gemini** assistant suggests which department to visit from a description of symptoms.

---

## At a glance

- Roles: **Patient**, **Doctor**, **Admin**, each with its own entry point and dashboard
- Booking: **slot generation** from working hours, lunch break and appointment length; conflicts and leave days are excluded
- Appointment lifecycle: **Scheduled → Arrived → In examination → Completed**, or **Cancelled / No-show**
- Security: **JWT**, `@PreAuthorize` role and **ownership** checks, rate limits, request tracing
- Languages: **eight interface languages**
- Quality: **218 backend tests** and **13 frontend unit tests** in CI

> **Live demo note:** the API runs on Render's free tier, which sleeps when idle. The first visit can show
> "Sunucu uyandırılıyor" (server waking up) for about a minute; after that the app responds normally.

---

## What it does

| Role | Can |
|---|---|
| **Patient** | Register, book and cancel appointments by department and doctor, see examination history, get notifications, describe symptoms to an optional AI department router |
| **Doctor** | See the daily schedule, record examinations, diagnoses and prescriptions, request leave |
| **Admin** | Manage departments, polyclinics, doctors and patients, approve doctor requests and leave, configure working hours and appointment length |

<table>
<tr>
<td width="50%"><img src="docs/screenshots/doctor-dashboard.png" alt="Doctor dashboard" /><br /><sub><b>Doctor:</b> today's appointments and leave requests</sub></td>
<td width="50%"><img src="docs/screenshots/patient-dashboard.png" alt="Patient dashboard" /><br /><sub><b>Patient:</b> upcoming appointments, department and doctor search</sub></td>
</tr>
<tr>
<td><img src="docs/screenshots/admin-patient-management.png" alt="Patient management" /><br /><sub><b>Admin:</b> patient records with barcode lookup</sub></td>
<td><img src="docs/screenshots/login-role-selection.png" alt="Role selection" /><br /><sub>Separate entry points per role</sub></td>
</tr>
</table>

---

## Tech stack

| Area | Technologies |
|---|---|
| Backend | Java 17, Spring Boot 3, Spring Security, Spring Data JPA, Flyway, Actuator + Prometheus |
| Frontend | Next.js 16, React 19, eight interface languages |
| Data | MySQL 8 in production (Aiven), H2 in tests |
| AI | Google Gemini (optional symptom → department routing) |
| Quality | JUnit 5, Mockito, Spring Security Test, JaCoCo, GitHub Actions, Docker |

---

## Core features

### 1) Appointment booking
- The patient picks a department, a doctor and a day; the API returns only the **bookable slots**.
- A booking request is accepted only if its time is **in that list**, so a taken slot, a time outside working hours or a past time is refused.
- Times must be on whole minutes.

### 2) Appointment lifecycle
- New appointments start as **Scheduled**; the hospital marks **Arrived** at check-in and **In examination** when the doctor calls the patient in.
- A future appointment cannot be marked **Completed** or **No-show**, and a completed appointment cannot be cancelled.
- Patients can see an **estimated wait time** for their appointment.

### 3) Examinations
- Doctors record examinations, diagnoses and prescriptions; patients see them in their history.

### 4) Doctor leave
- Doctors request leave; admins approve it. On an approved leave day the doctor has **no bookable slots**.

### 5) Hospital organisation
- Admins manage departments, polyclinics, doctors and patients (with barcode lookup) and set **working hours, lunch break and appointment length** for the whole hospital.

### 6) AI department routing (optional)
- A patient describes symptoms and Gemini **suggests a department**. It is never a diagnosis. Without `GEMINI_API_KEY` a built-in demo fallback answers.

---

## Architecture

```mermaid
flowchart LR
    WEB["Next.js 16 · React 19<br/>Vercel"] -- "REST · JWT" --> API
    subgraph API["Spring Boot 3 · Render"]
        SEC["Security: JWT, role and ownership checks,<br/>rate limits, request tracing"] --> MOD["Domain modules<br/>appointment · doctor · patient · examination<br/>department · polyclinic · notification · leave"]
    end
    MOD --> DB[("MySQL 8 · Aiven<br/>Flyway migrations")]
    MOD -. optional .-> AI["Gemini<br/>symptom → department"]
```

A modular monolith: each domain has its own `api`, `impl` and `web` packages. Authorization is checked per
endpoint with `@PreAuthorize`, including ownership rules (a patient sees only their own appointments).

### Main modules (`src/main/java/com/hospital/appointmentsystem/`)
- **`appointment`**: booking, slot generation, status changes, cancellation, wait time
- **`doctor`**, **`patient`**, **`user`**: accounts and profiles
- **`examination`**: examinations, diagnoses, prescriptions
- **`department`**, **`polyclinic`**: hospital structure
- **`doctorleave`**: leave requests and approval
- **`setting`**: working hours, lunch break, appointment length
- **`notification`**, **`stats`**, **`ai`**, **`security`**: notifications, dashboards, symptom routing, JWT and access rules

---

## How booking works, step by step

`AppointmentServiceImpl.getAvailableSlots(doctorId, date)` builds the list of free times:

1. **Past day?** No slots.
2. **Doctor on approved leave that day?** No slots.
3. **Read the hospital settings:** work start and end, lunch start and end, appointment length. Invalid settings (length ≤ 0, start after end) are refused instead of producing a broken schedule.
4. **Collect the doctor's active appointments** that day: *Scheduled*, *Arrived* and *In examination* all occupy a slot, not only *Scheduled*.
5. **Walk the day** from work start in steps of the appointment length, while the slot still ends before work end:
   - skip a slot that **overlaps the lunch break**,
   - skip a slot that is **already booked**,
   - on today's date, skip a slot that is **already in the past**.
6. Return the remaining times, for example `09:00, 09:15, 09:30 …`.

`createAppointment` then finds the patient and the doctor, checks the requested time against this list, and saves the appointment as **Scheduled**. Rescheduling runs the same check.

---

## Setup and running

### Requirements
- Java 17 and Maven
- Node.js
- Docker (or a local MySQL 8)

### Clone
```bash
git clone https://github.com/akifkeklik/hospital-management-system.git
cd hospital-management-system
```

### Configure
```bash
cp .env.example .env          # set ADMIN_PASSWORD, JWT_SECRET and the database values
```

### Run
```bash
docker compose up -d --build           # Spring Boot on :8080, MySQL on :3307
cd frontend && npm ci && npm run dev   # http://localhost:3000
```

In the `dev` profile, test users are created (doctor `88888888888`, patient `99999999999`, password from
`TEST_USER_PASSWORD`). The admin password always comes from `ADMIN_PASSWORD`; there is no default.

### Test
```bash
mvn verify                           # 218 backend tests on H2, external services mocked
cd frontend && npm run lint && npm test && npm run build   # 13 frontend unit tests
```

CI runs both on every push. Coverage reports are produced by JaCoCo in `target/site/jacoco`.

---

## Status and known limits

This is a portfolio project, not a certified medical system.

- **Schema management:** Flyway runs the migrations, but `ddl-auto` still defaults to `update` because the
  production schema was first created by Hibernate. Switching the default to `validate` needs a baseline
  migration that matches production first; see the postmortem.
- **Frontend:** JavaScript. Unit tests cover the API client, error translation and translations: every
  language must have every key, and every key the code uses must exist. Screens themselves are checked
  manually; there are no browser tests yet.
- **AI symptom routing** is a suggestion for which department to see, never a diagnosis.

> **Note:** Configuration, API endpoints, security controls, deployment and password reset are documented in
> [docs/REFERENCE.md](docs/REFERENCE.md).

## License

[MIT](LICENSE) · Built by [Akif Keklik](https://github.com/akifkeklik)
