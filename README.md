# 🏥 Hospital Appointment Booking System

## 📌 Project Overview

The Hospital Appointment Booking System is an online platform designed
to simplify the process of scheduling appointments between patients
and doctors.

The system allows patients to search for doctors, check availability,
book appointments, and manage their bookings.

Doctors can manage their availability and view scheduled appointments.

This project follows the Agile Scrum methodology and uses MoSCoW
prioritization for product backlog management.

---

## 🎯 Problem Statement

A hospital plans to develop an online appointment scheduling system
to improve patient convenience and hospital efficiency.

The system aims to:

- Reduce patient waiting time.
- Simplify appointment scheduling.
- Prevent double booking.
- Improve doctor availability management.
- Reduce manual administrative work.
- Provide a user-friendly appointment booking platform.

---

## 👥 Stakeholders

The main stakeholders are:

1. Patients
2. Doctors
3. Hospital Administration
4. Development Team
5. Scrum Master
6. Product Owner

---

## 📋 1. Functional User Stories

User stories describe the requirements of the system from
the user's perspective.

### 👤 Patient User Stories

| ID | User Story | Priority |
|----|------------|----------|
| US01 | As a patient, I want to register and log in so that I can access the system. | Must Have |
| US02 | As a patient, I want to search for doctors by specialization so that I can find the right doctor. | Must Have |
| US03 | As a patient, I want to view available appointment slots so that I can choose a suitable time. | Must Have |
| US04 | As a patient, I want to book an appointment online so that I can avoid waiting in queues. | Must Have |
| US05 | As a patient, I want to cancel or reschedule appointments so that I can manage my schedule. | Should Have |
| US06 | As a patient, I want to receive appointment reminders so that I do not miss appointments. | Should Have |
| US07 | As a patient, I want to view appointment history so that I can track previous visits. | Could Have |

### 👨‍⚕️ Doctor User Stories

| ID | User Story | Priority |
|----|------------|----------|
| US08 | As a doctor, I want to log in securely so that I can access my dashboard. | Must Have |
| US09 | As a doctor, I want to manage my available time slots so that patients can book appointments. | Must Have |
| US10 | As a doctor, I want to view scheduled appointments so that I can plan my day. | Must Have |
| US11 | As a doctor, I want to approve or reject appointment requests so that I can manage my schedule. | Should Have |
| US12 | As a doctor, I want to view basic patient details so that I can prepare for consultations. | Should Have |
| US13 | As a doctor, I want to update appointment status so that I can track completed consultations. | Could Have |

---

## 📊 2. Product Backlog Prioritization

The project uses the MoSCoW prioritization technique.

### MoSCoW Categories

- **Must Have:** Essential features required for the system.
- **Should Have:** Important features that improve functionality.
- **Could Have:** Optional features that enhance user experience.
- **Won't Have:** Features excluded from the current release.

### Prioritized Product Backlog

| Priority | Feature | User Story ID |
|----------|---------|---------------|
| Must Have | Patient Registration and Login | US01 |
| Must Have | Doctor Search | US02 |
| Must Have | View Available Slots | US03 |
| Must Have | Appointment Booking | US04 |
| Must Have | Doctor Login | US08 |
| Must Have | Doctor Availability Management | US09 |
| Must Have | View Scheduled Appointments | US10 |
| Should Have | Cancel or Reschedule Appointments | US05 |
| Should Have | Appointment Reminders | US06 |
| Should Have | Approve or Reject Appointments | US11 |
| Should Have | View Patient Details | US12 |
| Could Have | Appointment History | US07 |
| Could Have | Update Appointment Status | US13 |
| Won't Have | Online Payment Integration | Future Release |
| Won't Have | AI-Based Doctor Recommendations | Future Release |

---

## 🚀 3. Sprint Planning and Release Strategy

The project is divided into three sprints.

**Sprint Duration:** 2 Weeks

**Total Planned Duration:** 6 Weeks

### 🟢 Sprint 1: Authentication and Doctor Search

**Duration:** Week 1–2

**Sprint Goal:**

Develop the basic structure of the system and implement
user authentication.

#### Features

- Patient registration
- Patient login
- Doctor login
- Doctor profile listing
- Search doctors by specialization
- Basic dashboards

#### Deliverables

- Working registration and login modules
- Doctor search functionality
- Basic patient and doctor dashboards

#### Expected Outcome

Patients and doctors can log in successfully,
and patients can search for doctors.

---

### 🟡 Sprint 2: Appointment Booking System

**Duration:** Week 3–4

**Sprint Goal:**

Implement the core appointment scheduling functionality.

#### Features

- Doctor availability management
- View available appointment slots
- Appointment booking
- View scheduled appointments
- Double-booking prevention
- Booking confirmation

#### Deliverables

- Appointment booking module
- Doctor availability dashboard
- Appointment schedule management

#### Expected Outcome

Patients can successfully book appointments
with available doctors.

**Milestone: MVP Release**

---

### 🔵 Sprint 3: Appointment Management

**Duration:** Week 5–6

**Sprint Goal:**

Improve appointment management and prepare
the enhanced system for deployment.

#### Features

- Appointment cancellation
- Appointment rescheduling
- Email or SMS reminders
- Doctor approval or rejection
- Basic patient information display
- Integration testing
- Security testing
- Bug fixing

#### Deliverables

- Enhanced appointment management
- Notification functionality
- Tested application

#### Expected Outcome

A more complete appointment booking system
with improved user experience.

---

## 📅 4. Sprint Summary

| Sprint | Duration | Focus | Deliverable |
|--------|----------|-------|-------------|
| Sprint 1 | Week 1–2 | Authentication and Doctor Search | Login and Search Modules |
| Sprint 2 | Week 3–4 | Appointment Scheduling | MVP Release |
| Sprint 3 | Week 5–6 | Appointment Management and Testing | Enhanced Release |

---

## ⭐ 5. Minimum Viable Product (MVP)

### What is an MVP?

A Minimum Viable Product is the simplest version of a product
that provides essential functionality to users.

The MVP for this project focuses on the core appointment
booking process.

### MVP Features

- Patient registration
- Patient login
- Doctor login
- Doctor search
- Doctor availability management
- View appointment slots
- Appointment booking
- View scheduled appointments
- Double-booking prevention
- Booking confirmation

### MVP Workflow

1. Patient registers or logs in.
2. Patient searches for a doctor.
3. Patient checks available appointment slots.
4. Patient selects a date and time.
5. Patient confirms the appointment.
6. System saves the booking.
7. Doctor views the appointment.

### MVP Acceptance Criteria

The MVP is considered ready when:

- [ ] Patients can register successfully.
- [ ] Patients can log in securely.
- [ ] Doctors can log in securely.
- [ ] Patients can search for doctors.
- [ ] Doctors can manage availability.
- [ ] Patients can view available slots.
- [ ] Patients can book appointments.
- [ ] Double booking is prevented.
- [ ] Doctors can view scheduled appointments.
- [ ] Essential functional and security tests pass.

**MVP Target:** End of Sprint 2 (Week 4)

---

## 🗺️ 6. Product Roadmap

The roadmap highlights major development activities
and project milestones.

| Timeline | Phase | Key Activities | Milestone |
|----------|-------|----------------|-----------|
| Week 1 | Sprint 1 | Requirement Analysis and Database Design | Project Foundation |
| Week 2 | Sprint 1 | Login, Registration, Doctor Search | Authentication Completed |
| Week 3 | Sprint 2 | Doctor Availability and Slot Management | Scheduling Module |
| Week 4 | Sprint 2 | Appointment Booking and Testing | MVP Release |
| Week 5 | Sprint 3 | Cancellation, Rescheduling, Notifications | Enhanced Features |
| Week 6 | Sprint 3 | Integration Testing, Security Testing, Deployment | Final Release |

---

## 🏁 7. Key Milestones

### Milestone 1: Requirement Finalization

- Identify patient requirements.
- Identify doctor requirements.
- Prepare product backlog.
- Prioritize user stories.

### Milestone 2: Authentication Completed

- Patient registration
- Patient login
- Doctor login
- Doctor search

### Milestone 3: Appointment Booking Completed

- Appointment slot management
- Appointment booking
- Double-booking prevention

### Milestone 4: MVP Deployment

- Complete core functionality.
- Perform essential testing.
- Deploy initial version.

### Milestone 5: Enhanced Features Completed

- Appointment cancellation
- Appointment rescheduling
- Appointment reminders
- Doctor appointment management

### Milestone 6: Final Release

- Integration testing
- Security testing
- Bug fixing
- Final deployment

---

## 🔄 8. System Workflow

```text
START
  |
  v
Patient Registration / Login
  |
  v
Search Doctor
  |
  v
View Available Slots
  |
  v
Select Date and Time
  |
  v
Book Appointment
  |
  v
Check Slot Availability
  |
  +---- Slot Unavailable ----> Select Another Slot
  |
  v
Confirm Appointment
  |
  v
Save Appointment
  |
  v
Doctor Views Appointment
  |
  v
END
```

---

## 🧪 9. Testing Strategy

The following testing activities are planned:

### Functional Testing

- Verify patient registration.
- Verify login functionality.
- Verify doctor search.
- Verify appointment booking.
- Verify appointment cancellation.

### Integration Testing

- Test interaction between modules.
- Verify appointment data is saved correctly.
- Verify doctor availability updates after booking.

### Security Testing

- Verify secure authentication.
- Verify role-based access.
- Protect sensitive patient information.

### User Acceptance Testing

- Verify the system meets patient requirements.
- Verify the system meets doctor requirements.
- Confirm appointment booking works correctly.

---

## 🔮 10. Future Enhancements

The following features may be implemented
in future releases:

- Online payment integration
- AI-based doctor recommendations
- Video consultation
- Electronic medical records integration
- Mobile application
- Advanced analytics dashboard

---

## ✅ 11. Expected Outcomes

### For Patients

- Easy appointment booking
- Reduced waiting time
- Convenient doctor search
- Better appointment management

### For Doctors

- Organized appointment schedules
- Easy availability management
- Reduced scheduling conflicts
- Improved time management

### For Hospital Administration

- Reduced manual work
- Improved scheduling efficiency
- Centralized appointment records
- Better patient experience

---

## 📌 12. Conclusion

The Hospital Appointment Booking System is planned
using Agile Scrum methodology.

The development process consists of three sprints:

1. Sprint 1: Authentication and Doctor Search
2. Sprint 2: Appointment Booking and MVP Release
3. Sprint 3: Appointment Management and Final Release

MoSCoW prioritization ensures that essential features
are developed first.

The MVP is targeted for completion by the end of Sprint 2,
while the enhanced release is planned for Sprint 3.

This approach supports incremental development,
continuous testing, and efficient delivery.

---

## 👨‍💻 Project Information

**Project Name:** Hospital Appointment Booking System

**Development Methodology:** Agile Scrum

**Prioritization Technique:** MoSCoW

**Number of Sprints:** 3

**Sprint Duration:** 2 Weeks

**Total Planned Duration:** 6 Weeks

**MVP Release:** Sprint 2

**Enhanced Release:** Sprint 3

---

## 📄 License

This project is intended for educational and academic purposes.# Hospital-Appointment-Booking-System
An online hospital appointment booking system for patients and doctors.
