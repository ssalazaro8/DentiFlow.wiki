# Deliverable 1
## Project definition and Software Requirements Specification

### 1. Introduction

#### 1.1 Product Perspective

DentiFlow is a web-based application designed to improve communication and workflow management between dental clinics and dental laboratories. The platform centralizes the registration, assignment, tracking, and delivery of dental cases, replacing inefficient communication methods such as phone calls, emails, spreadsheets, and instant messaging applications.

The application is being developed as an academic Software Engineering project using an agile development methodology based on Scrum. DentiFlow provides a centralized platform where dental clinics, laboratory administrators, and dental technicians can collaborate efficiently throughout the entire lifecycle of a dental case, improving traceability, organization, and communication between all stakeholders.

| Item | Description |
|------|-------------|
| **Deployment context** | Runs in a standard Node.js environment. The application can be executed locally during development and deployed on a web server. |
| **System interfaces** | Responsive web application accessible through modern web browsers. |
| **User interfaces** | HTML, CSS, JavaScript, React, Bootstrap, and responsive design principles. |
| **Hardware interfaces** | Desktop computers, laptops, tablets, and smartphones with Internet access. |
| **Software interfaces** | React, NestJS, PostgreSQL, Git, GitHub, JWT Authentication, REST API. |
| **Communication interfaces** | HTTP/HTTPS protocol. |
| **Operations** | Users interact with the platform through a web browser to create, assign, monitor, and manage dental laboratory cases throughout their lifecycle. |
| **Site adaptation requirements** | Compatible with modern browsers such as Google Chrome, Mozilla Firefox, Microsoft Edge, and Safari. |

---

#### 1.2 Product Functions

The first version of DentiFlow provides the essential functionality required to manage dental laboratory cases from creation to final delivery.

The system allows users to:

- Authenticate and securely access the platform.
- Register and manage dental clinics.
- Register and manage laboratory users.
- Create and manage dental cases.
- Upload treatment-related files (prescriptions, images, STL files, and supporting documents).
- Assign dental cases to laboratory technicians.
- Update and monitor the status of each dental case.
- Track the complete lifecycle of every case.
- View pending, active, completed, and delivered cases.
- Manage users and role-based permissions.
- Access dashboards with relevant case information.
- Receive notifications about important case updates.

---

#### 1.3 User characteristics

**Primary users — Dental Laboratories, Dental Technicians, Lab Managers:** Technical/manual professionals with deep domain expertise in prosthodontics and lab production processes, but generally moderate computer literacy. They require an interface with low navigation complexity, minimal typing, and clear visual status indicators, since they operate the system throughout a busy production day, often on shared tablets or desktops at production stations.

**Secondary users — Dental Clinics, Dentists, Dental Assistants:** Healthcare professionals with basic-to-moderate computer literacy who interact with the system primarily to place orders, upload clinical files, track case status, and communicate with the laboratory. They value speed and clarity over configurability, and may access the system from clinic desktops or personal devices between patient appointments.

**Lab Managers (administrative role):** Users responsible for configuring workflows, users, inventory, and reviewing analytics; assumed to have higher administrative/business literacy.

No user group is assumed to have specific accessibility needs identified at this stage, but the interface should follow general web accessibility good practices given the mixed technical background of users.

---

#### 1.4 Limitations

1. **Regulatory policies:** The system must comply with Colombian personal-data-protection regulation (Ley 1581 de 2012 - Habeas Data) given that it stores clinical and personal patient information.

2. **Hardware limitations:** Upload speed and device storage of end users may constrain the maximum size of STL/X-ray files that can be practically uploaded.

3. **Interfaces to other applications:** Integration with third-party accounting/ERP systems used by some laboratories is not included in the first release.

4. **Parallel operation:** During adoption, some clinics may continue using WhatsApp or paper forms in parallel with DentFlow, which may create temporary duplicate or inconsistent records that the system does not attempt to reconcile automatically.

5. **Audit functions:** All create/update/delete actions on cases, patient records, and billing must be logged for traceability.

6. **Control functions:** Role-based permissions must restrict which user types can create, edit, approve, or delete case and billing records.

7. **Signal handshake protocols:** Not applicable; the system does not interface with industrial control signals.

8. **Quality requirements:** The system must maintain high availability given that laboratories depend on it for daily production coordination.

9. **Criticality of the application:** High — a failure or data loss could interrupt active dental case production and affect patient treatment timelines.

10. **Safety and security considerations:** Clinical files and patient data must be encrypted in transit and at rest; access must be restricted by authenticated role.

11. **Physical/mental considerations:** None identified beyond general usability for users working under time pressure in a production environment.

---
### 2. Specific Requirements

#### 2.1 Functions

**FR-01 – Dental Case Management**
- Condition: When a dental clinic submits a new treatment request.
- System: DentiFlow
- Priority: Must Have (M)
- Requirement: The system shall register dental cases throughout their lifecycle.
- Object: Dental Case
- Validity: Each dental case must store patient information, clinic information, assigned technician, status, due date, and related files.

**FR-02 – Digital Case Files Management**
- Condition: When a clinic uploads digital files.
- System: DentiFlow
- Priority: Must Have (M)
- Requirement: The system shall store STL files, X-rays, photographs, prescriptions, and supporting documents.
- Object: Digital Case Files
- Validity: Uploaded files must link to the corresponding dental case.

**FR-03 – Production Workflow Management**
- Condition: When a dental case progresses through production.
- System: DentiFlow
- Priority: Must Have (M)
- Requirement: The system shall track the production workflow of every dental case.
- Object: Production Workflow
- Validity: Every workflow stage must store its updated status correctly.

**FR-04 – Dental Clinic Management**
- Condition: When a new client accesses the system.
- System: DentiFlow
- Priority: Must Have (M)
- Requirement: The system shall register dental clinics.
- Object: Dental Clinic
- Validity: Each clinic must maintain complete contact information and associated dental cases.

**FR-05 – Material Inventory Management**
- Condition: When inventory transactions occur.
- System: DentiFlow
- Priority: Must Have (M)
- Requirement: The system shall record laboratory inventory.
- Object: Inventory
- Validity: Inventory quantities must reflect available stock at all times.

**FR-08 – Patient Records**
- Condition: When a dental case is created.
- System: DentiFlow
- Priority: Must Have (M)
- Requirement: The system shall maintain patient records associated with dental cases.
- Object: Patient Records
- Validity: Each patient must link to one or more dental cases.
- *(🔧 Se elimina el duplicado que tenías también en Should Have — este requisito vive solo aquí, en Must Have.)*

**FR-15 – Authentication**
- Condition: When users request access to the application.
- System: DentiFlow
- Priority: Must Have (M)
- Requirement: The system shall authenticate users before granting access.
- Object: Authentication
- Validity: Only authenticated users must access protected resources.

**FR-16 – User Roles**
- Condition: When users perform system operations.
- System: DentiFlow
- Priority: Must Have (M)
- Requirement: The system shall enforce permissions based on user roles.
- Object: User Roles
- Validity: Permissions must restrict unauthorized operations.

**FR-21 – Laboratory User Management**
- Condition: When an administrator creates a laboratory account.
- System: DentiFlow
- Priority: Must Have (M)
- Requirement: The system shall register laboratory users.
- Object: Laboratory User
- Validity: Each user must store personal information, assigned role, and account status.

**FR-22 – Case Status History**
- Condition: When a dental case changes status.
- System: DentiFlow
- Priority: Must Have (M)
- Requirement: The system shall record case status history.
- Object: Case Status History
- Validity: Each status change must store the responsible user and timestamp.

**FR-23 – Workflow Stage Configuration**
- Condition: When a lab manager configures the laboratory's workflow.
- System: DentiFlow
- Priority: Must Have (M)
- Requirement: The system shall define the sequence of production workflow stages.
- Object: Workflow Stages
- Validity: Each laboratory's configured stage sequence must remain independent from other laboratories.

**FR-24 – Case File Download**
- Condition: When an authorized user requests a case file.
- System: DentiFlow
- Priority: Must Have (M)
- Requirement: The system shall provide authorized users with the ability to download files attached to a dental case.
- Object: Digital Case Files
- Validity: Only users associated with the case may download its files.
---