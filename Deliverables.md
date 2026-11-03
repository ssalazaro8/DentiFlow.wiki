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

**FR-08 – Laboratory Search**
- Condition: When a clinic or dentist searches for a laboratory.
- System: DentiFlow
- Priority: Must Have (M)
- Requirement: The system shall allow users to search laboratories based on location, rating, services offered, and availability.
- Object: Laboratory Search
- Validity: Search results must display only laboratories that match the selected filters.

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

**FR-06 – Production Dashboard**
- Condition: When users access the dashboard.
- System: DentiFlow
- Priority: Should Have (S)
- Requirement: The system should display key production indicators.
- Object: Dashboard
- Validity: Dashboard information must update in real time.

**FR-07 – Operational Reports**
- Condition: When users request operational data.
- System: DentiFlow
- Priority: Should Have (S)
- Requirement: The system should generate operational reports.
- Object: Reports
- Validity: Reports must summarize production performance and case status.

**FR-09 – Technician Assignment**
- Condition: When a new dental case arrives.
- System: DentiFlow
- Priority: Should Have (S)
- Requirement: The system should record technicians to dental cases.
- Object: Technician Assignment
- Validity: Assigned technicians must display in every dental case details.

**FR-10 – Case Tracking**
- Condition: When users monitor production status.
- System: DentiFlow
- Priority: Should Have (S)
- Requirement: The system should display the status of dental cases.
- Object: Case Tracking
- Validity: Users must identify the current production stage of every case.

**FR-11 – Production Timeline**
- Condition: When users review a dental case.
- System: DentiFlow
- Priority: Should Have (S)
- Requirement: The system should display a chronological timeline of the production process.
- Object: Production Timeline
- Validity: Timeline events must order according to execution date.

**FR-12 – Notifications**
- Condition: When the status of a dental case updates.
- System: DentiFlow
- Priority: Should Have (S)
- Requirement: The system should notify users about important case updates.
- Object: Notifications
- Validity: Notifications must identify the affected dental case and updated status.

**FR-13 – Material Tracking**
- Condition: When production consumes materials.
- System: DentiFlow
- Priority: Should Have (S)
- Requirement: The system should record materials consumed during each dental case.
- Object: Material Tracking
- Validity: Every material movement must link to a dental case.

**FR-14 – Laboratory Analytics**
- Condition: When users request analytical metrics.
- System: DentiFlow
- Priority: Should Have (S)
- Requirement: The system should compute laboratory performance analytics.
- Object: Analytics
- Validity: Analytics must compute from production and operational data.

**FR-25 – Case Search**
- Condition: When a user searches for a dental case.
- System: DentiFlow
- Priority: Should Have (S)
- Requirement: The system should search dental cases.
- Object: Dental Cases
- Validity: Search results must match the specified search criteria.

**FR-26 – Case Filtering**
- Condition: When a user filters dental cases.
- System: DentiFlow
- Priority: Should Have (S)
- Requirement: The system should filter dental cases.
- Object: Dental Cases
- Validity: Filtered results must satisfy the selected criteria.

**FR-27 – Delivery Registration**
- Condition: When a completed dental case is delivered.
- System: DentiFlow
- Priority: Should Have (S)
- Requirement: The system should record dental case deliveries.
- Object: Case Deliveries
- Validity: Each delivery must store the delivery date and destination clinic.

**FR-28 – Inventory Alerts**
- Condition: When a material reaches its minimum stock level.
- System: DentiFlow
- Priority: Should Have (S)
- Requirement: The system should notify users about low inventory levels.
- Object: Inventory Alerts
- Validity: Notifications must identify the affected material.

**FR-29 – Technician Workload**
- Condition: When a laboratory manager reviews technician assignments.
- System: DentiFlow
- Priority: Should Have (S)
- Requirement: The system should display technician workload.
- Object: Technician Workload
- Validity: Displayed workload must reflect active dental case assignments.

**FR-17 – Internal Chat**
- Condition: When users need to communicate.
- System: DentiFlow
- Priority: Could Have (C)
- Requirement: The system could transmit internal messages between dental clinics and laboratories.
- Object: Internal Chat
- Validity: Messages must associate with the corresponding dental case.

**FR-30 – Case Comments**
- Condition: When a user adds information to a dental case.
- System: DentiFlow
- Priority: Could Have (C)
- Requirement: The system could record case comments.
- Object: Case Comments
- Validity: Each comment must store its author and creation date.

**FR-31 – File Preview**
- Condition: When a user selects a digital case file.
- System: DentiFlow
- Priority: Could Have (C)
- Requirement: The system could preview digital case files.
- Object: Digital Case Files
- Validity: Previewed files must correspond to the selected dental case.

**FR-32 – Favorite Cases**
- Condition: When a user marks a dental case as a favorite.
- System: DentiFlow
- Priority: Could Have (C)
- Requirement: The system could record favorite dental cases.
- Object: Favorite Cases
- Validity: Favorite cases must remain associated with the authenticated user.

**FR-33 – Report Export**
- Condition: When a user requests an operational report.
- System: DentiFlow
- Priority: Could Have (C)
- Requirement: The system could export operational reports.
- Object: Reports
- Validity: Exported reports must preserve the displayed information.

**FR-34 – Delivery Calendar**
- Condition: When a user reviews scheduled deliveries.
- System: DentiFlow
- Priority: Could Have (C)
- Requirement: The system could display a delivery calendar.
- Object: Delivery Calendar
- Validity: Calendar entries must correspond to scheduled dental case deliveries.

**FR-35 – Email Notifications**
- Condition: When a dental case reaches a completed status.
- System: DentiFlow
- Priority: Could Have (C)
- Requirement: The system could send email notifications.
- Object: Email Notifications
- Validity: Each notification must identify the corresponding dental case.

**FR-36 – Case Archive**
- Condition: When a dental case is completed.
- System: DentiFlow
- Priority: Could Have (C)
- Requirement: The system could archive completed dental cases.
- Object: Case Archive
- Validity: Archived dental cases must remain available for consultation.

**FR-18 – Billing**
- Condition: Future product releases.
- System: DentiFlow
- Priority: Won't Have (W)
- Requirement: The system won't include billing and invoicing features in the MVP.
- Object: Billing
- Validity: Out of scope for the current release.

**FR-19 – Multi-tenant Support**
- Condition: Future product releases.
- System: DentiFlow
- Priority: Won't Have (W)
- Requirement: The system won't support multiple organizations within the same deployment.
- Object: Multi-tenant Support
- Validity: Out of scope for the MVP.

**FR-20 – AI Quality Assistant**
- Condition: Future product releases.
- System: DentiFlow
- Priority: Won't Have (W)
- Requirement: The system won't include AI-based quality inspection features in the MVP.
- Object: AI Quality Assistant
- Validity: Out of scope for the current release.

#### 2.2 Usability Requirements
- **UR01** — A first-time dentist user SHALL be able to create and submit a new laboratory order in 5 minutes or less without external assistance.
- **UR02** — At least 90% of participants in a usability test SHALL successfully upload an X-ray or STL file to an order on their first attempt.
- **UR03** — The order status and workflow stage SHALL be identifiable by the user within 3 seconds of viewing the order screen, measured through a usability test with representative users.
- **UR04** — The system's core screens (order creation, case tracking, chat) SHALL render correctly and remain fully operable on screen widths from 768px (tablet) to 1920px (desktop).
- **UR05** — Users SHALL require no more than 3 clicks to navigate from the main dashboard to any active order's detail view.
- **UR06** — In a post-task survey using a 5-point satisfaction scale, users SHALL report an average satisfaction score of at least 4.0 for the order creation workflow.
- **UR07** — The system SHALL display an inline, specific error message (not a generic error) for every input validation failure across all forms.
- **UR08** — A new laboratory technician SHALL be able to update an order's workflow stage without consulting documentation, verified with a task success rate of at least 85% in usability testing.

#### 2.3 Logical database requirements
- **DR01** — The database SHALL maintain distinct entities for Users, Roles, Laboratories (Tenants), Customers, Patients, Orders, Files, Workflow Stages, Chat Messages, Notifications, Inventory Items, Material Consumption, and Invoices, with defined relationships between them (e.g., one Patient has many Orders; one Order has many Files).

- **DR02** — Patient and order records SHALL be retained for a minimum of 5 years after the last associated activity, in line with typical clinical record-keeping practice, unless a deletion is explicitly requested and authorized.

- **DR03** — Every Order record SHALL enforce referential integrity to exactly one Patient record and exactly one Customer (clinic) record; deletion of a Patient or Customer with active Orders SHALL be prevented.

- **DR04** — Order and Timeline data SHALL be optimized for high-frequency read access, since order status is expected to be queried multiple times per minute across active laboratory tenants during business hours.

- **DR05** — Patient and Order search fields (patient name, identification number, order ID) SHALL be indexed to support search queries returning results within 2 seconds for databases of up to 50,000 patient records.

- **DR06** — The database SHALL store an immutable audit trail entry for every create, update, and delete operation on Orders, Patients, and Invoices, including the acting user, timestamp, and prior value.

- **DR07** — All data belonging to a given laboratory tenant SHALL be logically separated (e.g., via tenant identifier scoping) from data belonging to any other tenant, at the database query level.

- **DR08** — The database SHALL support automated daily backups with a defined recovery point objective (RPO) of 24 hours and be recoverable to a consistent state without loss of referential integrity between related entities.

### 3. Video

**Deliverable 1 — Project definition and SRS**

https://drive.google.com/drive/folders/1vcAfmTY0gtO0MD8VBH7oPdrurDiOuPEB?usp=sharing

---

# Deliverable 2
## Solution Design + Functionality Preview

### 1. Architecture & Data

#### 1.1 Deployment Diagram

<img width="1716" height="846" alt="Diagrama_Despliegue_DentiFlow2 drawio (1)" src="https://github.com/user-attachments/assets/53fc69b4-0e3e-4cc9-a5cd-9ceb495dc968" />

The application runs as a single Django process that serves the rendered HTML
directly to the browser. The nodes involved are:

| Node | Technology |
|---|---|
| Client | Web browser (HTML5, Bootstrap 5.3.3) |
| Application server | Django 5.2 over Python 3.11+ |
| Database | SQLite 3 (development) |
| File storage | Local file system, `media/` directory |

#### 1.2 Component Diagram

<img width="1536" height="1024" alt="ChatGPT Image 1 sept 2026, 01_06_20 p m" src="https://github.com/user-attachments/assets/700dec5e-9866-4d1e-95a7-0837dfd0e814" />

DentiFlow is organized as a **modular monolith** under Django's
Model-View-Template pattern. Each module separates its responsibilities into
four layers: `models` (data definition), `selectors` (read queries),
`services` (business logic and transactions) and `views` (presentation). The
views never query the ORM directly: they call the services, and those delegate
their reads to the selectors.

| Module | Responsibility | Depends on |
|---|---|---|
| `accounts` | Authentication and user roles | — |
| `clinics` | Dental clinic registry | — |
| `laboratories` | Laboratory registry, search and authorized users | — |
| `dental_cases` | Dental case lifecycle, attachments and production dashboard | `clinics`, `laboratories` |
| `documents` | Digital files associated with a case | `dental_cases` |
| `workflow` | Production stages, change history and stage configuration | `dental_cases`, `laboratories` |
| `inventory` | Laboratory materials | — |
| `users` | Laboratory personnel with role and account status | — |
| `reports` | Operational reports over production data | `dental_cases`, `workflow`, `laboratories` |

Access control is centralized in two modules, `dental_cases.permissions` and
`laboratories.permissions`, so that every other module applies the same rule.

#### 1.3 Data Model


<img width="2267" height="1949" alt="DentiFlow - Modelo Entidad-Relación Completo (Sprint actual) (1)" src="https://github.com/user-attachments/assets/daf3dcbf-8a89-48a9-b736-f385d92f84f3" />

The relational model is organized around four groups of entities:

- **Identity and access:** `User`, `Role`, `UserRole`, and the membership
  tables `ClinicUser` and `LaboratoryUser`.
- **Actors:** `Clinic`, `Laboratory`, `Dentist` and `Technician`.
- **Case lifecycle:** `DentalCase` as the central entity, with `CaseFile`
  for its attachments, `CaseTechnician` for the assignment and `Workflow`
  with `WorkflowStage` for its production progress.
- **Support:** `Material` and `MaterialMovement` for inventory,
  `Conversation`, `ConversationParticipant` and `Message` for communication,
  and `Rating` and `Notification` for feedback and alerts.

### 2. Mockups

#### Login 
<img src="https://github.com/user-attachments/assets/b1f3b89b-a527-42c5-9006-5a9a2ac26e16" width="600" style="max-width: 100%; height: auto;">

---

#### Registro Laboratorio
<img src="https://github.com/user-attachments/assets/e3d593a8-16a0-4b05-a14d-32188083d690" width="600" style="max-width: 100%; height: auto;">

---

#### Registo Clinica
<img src="https://github.com/user-attachments/assets/f74d304b-c518-4e1b-a57e-a66fedb8a3c5" width="600" style="max-width: 100%; height: auto;">

--- 

#### Vista Principal Laboratorio
<img src="https://github.com/user-attachments/assets/e34526dc-876c-4176-af05-4c6a5d996c3a" width="600" style="max-width: 100%; height: auto;">

---

#### Vista Principal Clinica
<img src="https://github.com/user-attachments/assets/a7b17bc5-6453-475a-b0a9-2ed6ee2f11fb" width="600" style="max-width: 100%; height: auto;">



### 3. Video

**Deliverable 2 — Solution Design + Functionality Preview**

https://drive.google.com/file/d/1OJ8RxRVnxujF2Kqahw_cVDMYSScTN87d/view?usp=sharing


# Deliverable 3

### 1. Architecture & Data
#### 1.1. Deployment Diagram

<img width="1717" height="771" alt="DentiFlow-DiagramaDespliegue drawio (2)" src="https://github.com/user-attachments/assets/48e37ecf-84fe-4e81-b8e6-912c1cb42d8a" />



#### 1.2. Component Diagram
<img width="1508" height="1178" alt="DentiFlow-DiagramaComponentes drawio" src="https://github.com/user-attachments/assets/774168cb-050a-4aec-a48f-28871dd57c63" />

#### 1.3. Data Model
<img width="1610" height="997" alt="DentiFlow-ModeloEntidadRelacion drawio (2)" src="https://github.com/user-attachments/assets/e1f86a4f-293b-471a-8402-a84f98082aa1" />


### 2. Corporate Image

#### Logo:

<img width="1169" height="873" alt="image" src="https://github.com/user-attachments/assets/10e1b7ff-8040-448d-a86b-7eb19ca20308" />


#### slogan: 

"Cada caso de principio a fin".

#### color palette

<img width="1169" height="873" alt="image" src="https://github.com/user-attachments/assets/722c240b-cbb7-4f85-b162-c19525eda0e0" />

### 3. Videos 

#### Video Equipo
https://drive.google.com/file/d/1L-dW5X9L86yUxu8oE5AdJITU_X6t-OjI/view?usp=sharing

#### Video experiencia de usuario
https://drive.google.com/file/d/1tlJmx8XvQv2e7exSxl3vzHpKSl-Rev4u/view?usp=sharing



# Deliverable 4
## PMV + Documentation

---

### 1. Validation of Product Vision and Course Requirements

#### 1.1. Product Vision Board Validation

How the final product fulfills each element of the Product Vision Board defined at the beginning of the project.

| Element | Initial Definition | Achievement Level | Evidence |
|---|---|---|---|
| Vision | _TODO_ | _TODO_ | _TODO_ |
| Target group | _TODO_ | _TODO_ | _TODO_ |
| Needs | _TODO_ | _TODO_ | _TODO_ |
| Product | _TODO_ | _TODO_ | _TODO_ |
| Business Goals | _TODO_ | _TODO_ | _TODO_ |

#### 1.2. Data Analytics Requirement Validation

How the project incorporates data analytics capabilities.

| Analytics Feature | Data Used | Insight Generated | Decision Supported |
|---|---|---|---|
| Production Dashboard (FR-06) | _TODO_ | _TODO_ | _TODO_ |
| Operational Reports (FR-07) | _TODO_ | _TODO_ | _TODO_ |
| Laboratory Analytics (FR-14) | _TODO_ | _TODO_ | _TODO_ |
| Technician Workload (FR-29) | _TODO_ | _TODO_ | _TODO_ |
| _TODO_ | _TODO_ | _TODO_ | _TODO_ |

#### 1.3. Project Requirements

All functional requirements from Deliverable 1, with their development status. Requirements added during development go at the end of the table.

| Requirement Identifier | Requirement Description | Developed (Yes / No) | Sprint | Responsible Team Member |
|---|---|---|---|---|
| FR-01 | Dental Case Management | | | |
| FR-02 | Digital Case Files Management | | | |
| FR-03 | Production Workflow Management | | | |
| FR-04 | Dental Clinic Management | | | |
| FR-05 | Material Inventory Management | | | |
| FR-08 | Laboratory Search | | | |
| FR-15 | Authentication | | | |
| FR-16 | User Roles | | | |
| FR-21 | Laboratory User Management | | | |
| FR-22 | Case Status History | | | |
| FR-23 | Workflow Stage Configuration | | | |
| FR-24 | Case File Download | | | |
| FR-06 | Production Dashboard | | | |
| FR-07 | Operational Reports | | | |
| FR-09 | Technician Assignment | | | |
| FR-10 | Case Tracking | | | |
| FR-11 | Production Timeline | | | |
| FR-12 | Notifications | | | |
| FR-13 | Material Tracking | | | |
| FR-14 | Laboratory Analytics | | | |
| FR-25 | Case Search | | | |
| FR-26 | Case Filtering | | | |
| FR-27 | Delivery Registration | | | |
| FR-28 | Inventory Alerts | | | |
| FR-29 | Technician Workload | | | |
| FR-17 | Internal Chat | | | |
| FR-30 | Case Comments | | | |
| FR-31 | File Preview | | | |
| FR-32 | Favorite Cases | | | |
| FR-33 | Report Export | | | |
| FR-34 | Delivery Calendar | | | |
| FR-35 | Email Notifications | | | |
| FR-36 | Case Archive | | | |
| FR-18 | Billing (Won't Have, out of scope) | No | — | — |
| FR-19 | Multi-tenant Support (Won't Have, out of scope) | No | — | — |
| FR-20 | AI Quality Assistant (Won't Have, out of scope) | No | — | — |
| _TODO_ | _New requirement added during development_ | | | |

#### 1.4. Deployment Validation

- **Deployment URL:** _TODO_
- **Screenshot of the deployed application:** _TODO (insertar imagen)_
- **Deployment limitations:** _TODO_

<!-- Si la aplicación no es pública, explicar el motivo y adjuntar evidencia alternativa del despliegue exitoso. -->

---

### 2. System Design

#### 2.1. Deployment View

_Deployment Diagram (UML) que muestra cómo se integran los elementos del sistema: producto físico, software, hardware y redes. Incluir nombres y versiones de las tecnologías._

<img src="_TODO_" alt="Deployment Diagram" width="800">

| Node | Technology | Version |
|---|---|---|
| Client | Web browser | _TODO_ |
| Application server | _TODO_ | _TODO_ |
| Database | _TODO_ | _TODO_ |
| File storage | _TODO_ | _TODO_ |

#### 2.2. Implementation View

_Component Diagram (UML) con los módulos de software y sus relaciones de dependencia. Debe representar todos los requisitos funcionales desarrollados._

<img src="_TODO_" alt="Component Diagram" width="800">

#### 2.3. Data Model

_Modelo de datos del software (se sugiere un modelo relacional estandarizado)._

<img src="_TODO_" alt="Data Model" width="800">

---

### 3. Usability Analysis

### 3. Usability Analysis

Two usability validation activities were conducted with potential users:

- **Heuristic review with a UX/UI expert from Sapiencia:** evaluated navigation, visual hierarchy and contrast across the case screens, technician assignment and stage analytics.
- **Walkthrough with an endodontist** (a relative of a team member's classmate), acting as a potential clinic user: checked the status of her cases and the delivery information, without prior guidance.

| Usability Issue | Severity (High / Medium / Low) | Improvement implemented |
|---|---|---|
| The production timeline failed with a server error when a stage change had no responsible user recorded. | High | Implemented: the timeline shows "System" when no responsible user is recorded. |
| Technician assignment showed no information about each technician's current load, so the laboratory could not balance work. | High | Implemented: the assignment screen shows a workload table (active cases and cases completed in the last 30 days), highlighting technicians with no active cases and the one with the highest load. |
| Users could not see which cases each technician was handling or how far along they were. | Medium | Implemented: a per-laboratory "Technicians" page lists each technician's cases with stage and a progress bar. |
| The laboratory could not identify production bottlenecks. | Medium | Implemented: a stage analytics screen shows the average time per stage, with filters by service type and date range, and highlights the slowest stage. |
| The "Delivery Information" block had low-contrast labels on a solid green background, making it hard to read. | Medium | Implemented: the block uses a light green background with readable labels. |
| The case list shows "No dental cases registered" to users not authorized for any laboratory, which looks like an empty system. | High | Planned: show a message explaining that access depends on laboratory authorization. |
| The "Assign technician" button only appears when a case is accepted, and users did not know why it was missing on other cases. | Medium | Planned: show a short hint explaining when assignment becomes available. |

### 4. Repository

Repositorio en GitHub: _TODO (enlace)_

- Cada integrante debe tener commits en el repositorio.
- Cada commit con comentario descriptivo que indique el requisito que se desarrolla.

**README – requisitos previos e instalación**

- Librerías que deben instalarse antes de ejecutar el programa: _TODO_
- Comandos de instalación (con sus parámetros): _TODO_

**README – ejecución**

- Comandos para ejecutar el programa (con sus parámetros): _TODO_

---

### 5. Executive Project Infographic

<img src="_TODO_" alt="Executive Project Infographic" width="800">

- **Project Overview:** Nombre del proyecto _TODO_ · Integrantes _TODO_ · Product Owner / Cliente _TODO_
- **Problem Statement (máx. 50 palabras):** _TODO_
- **Proposed Solution (máx. 100 palabras):** _TODO_
- **System Snapshot:** _TODO (al menos una captura de la funcionalidad principal)_
- **Implemented Features:** _TODO (iconos, diagramas o descripciones cortas)_
- **Technology Stack:** _TODO_
- **Project Links:** Repositorio _TODO_ · Aplicación desplegada _TODO_

---

### 6. Limitations and Future Work

#### 6.1. Technical Limitations

_TODO: explicación breve de cada limitación técnica._

#### 6.2. Functional Limitations

_TODO: explicación breve de cada limitación funcional._

#### 6.3. Planned but Not Completed

_TODO: funcionalidades planeadas que no se completaron (p. ej., requisitos Could Have pendientes)._

#### 6.4. Future Enhancements

_TODO: mejoras futuras que aumentarían el valor del sistema (p. ej., FR-18 Billing, FR-19 Multi-tenant, FR-20 AI Quality Assistant)._

---

### 7. Project Management

#### 7.1. Backlog

_Requisitos con criterios de aceptación, estado actualizado, tareas y responsables._

| ID | User Story / Requirement | Acceptance Criteria | Status | Tasks | Responsible |
|---|---|---|---|---|---|
| _TODO_ | _TODO_ | _TODO_ | _TODO_ | _TODO_ | _TODO_ |

#### 7.2. Weekly Meetings

_Registrar cada reunión semanal. Cada estudiante responde: ¿Qué hice la semana pasada? ¿Qué voy a hacer esta semana? ¿Hay obstáculos?_ Las reuniones con el Product Owner deben registrarse también.

**Semana _TODO_ — fecha _TODO_**

| Integrante | ¿Qué hice la semana pasada? | ¿Qué voy a hacer esta semana? | ¿Obstáculos? |
|---|---|---|---|
| _TODO_ | _TODO_ | _TODO_ | _TODO_ |

#### 7.3. Retrospective

_Registrar la retrospectiva de cada Sprint, después de la Sprint Review._

**Sprint _TODO_**

- **¿Qué debemos seguir haciendo? (buenas prácticas):** _TODO_
- **¿Qué debemos empezar a hacer? (mejoras de proceso):** _TODO_
- **¿Qué debemos dejar de hacer? (problemas de proceso y cuellos de botella):** _TODO_

---

### 8. Sprint Review

_La revisión se realiza en clase._

- **Pitch:** _TODO (un solo integrante)_
- **Demo por integrante** (funcionalidades más representativas del problema, sobre la aplicación desplegada):
  - _TODO integrante 1 — requisitos desarrollados en el Sprint_
  - _TODO integrante 2 — requisitos desarrollados en el Sprint_

---

#

