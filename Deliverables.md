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

The table compares the final product with each element of the [Product Vision Board](https://github.com/ssalazaro8/DentiFlow/wiki/Activities) defined at the beginning of the project.

| Element | Initial Definition | Achievement Level | Evidence |
|---|---|---|---|
| **Vision** | A web platform for dental laboratories, clinics and dentists that centralizes order management, real-time tracking, communication, inventory and billing, replacing WhatsApp, spreadsheets and paper. | **High.** Orders, tracking, inventory and in-app communication are centralized in one web application. Billing was left out of scope (FR-18, Won't Have). | A case is created by the clinic, accepted by the laboratory, assigned to a technician, moved through the production stages and delivered, all inside DentiFlow. Every change is recorded with its responsible user and date (FR-01, FR-09, FR-10, FR-22, FR-27). |
| **Target group** | Primary users: dental laboratories, dental technicians and lab managers. Secondary users: dental clinics, dentists and dental assistants. | **High.** Each group has its own role, home page and menu. | FR-16 defines four roles: laboratory **administrator** (lab manager), **receptionist**, **technician** and **clinic**. Dentists and assistants use the clinic account or a personal account that only creates and follows its own cases. |
| **Needs** | Manual workflows (WhatsApp, calls, spreadsheets, paper) cause poor communication, delays, high costs and lack of traceability. The benefit expected was a centralized workflow with real-time tracking and better communication. | **High.** The questions that used to be answered by phone ("where is my case?", "when will it arrive?") are answered by the system. | Case tracking and production timeline (FR-10, FR-11), notifications on every status change (FR-12), delivery calendar with overdue cases highlighted (FR-34) and the clinic view, where each clinic sees only its own cases (FR-16). |
| **Product** | 20 features: Authentication, User Roles, Order Management, Patient Records, File Upload, Case Tracking, Real-time Timeline, Technician Assignment, Workflow Management, Chat, Notifications, Inventory, Material Tracking, Customer Management, Billing, Reports, Dashboard, Analytics, Multi-tenant Support and AI Quality Assistant. | **15 of the 17 features in scope were delivered.** The three Won't Have features (Billing, Multi-tenant Support, AI Quality Assistant) were out of scope from the start. | Not delivered: **Chat** (Could Have) and a dedicated **Patient Records** module; the patient information is written in the description of the case. The full list of requirements and their status is in section 1.3. |
| **Business Goals** | Reduce turnaround times, improve operational efficiency, lower operational costs, digitize dental workflows, increase customer satisfaction and launch a scalable SaaS platform. | **Partial.** The workflow is fully digitized and the laboratory can now measure its turnaround, but the impact on costs and satisfaction can only be confirmed with real laboratories over time. | The analytics features measure the goals directly: average production time and on-time deliveries (FR-14), slowest production stage (FR-37), technician workload (FR-29) and material consumption (FR-38). The application is deployed on AWS (section 1.4); a multi-tenant SaaS remains future work (section 6). |

#### 1.2. Data Analytics Requirement Validation

DentiFlow turns the data that the laboratory already records while it works (cases, stage changes, deliveries and material consumption) into indicators for decision making. Every analytics screen only uses the data of the user's own laboratory.

| Analytics Feature | Data Used | Insight Generated | Decision Supported |
|---|---|---|---|
| **Production Dashboard (FR-06)** | Status of the cases of the laboratory. | How many cases are pending, in progress and completed, and how they are distributed by status. | Where to focus the work of the day, for example accepting the pending cases before they accumulate. |
| **Operational Reports (FR-07, FR-33)** | Cases filtered by date range and status, with their stage and due date. | Totals by status, overdue cases, average turnaround of the finished cases and distribution by production stage. Exportable to CSV. | Reviewing the performance of a period, following up the overdue cases and sharing the figures outside the system. |
| **Laboratory Analytics (FR-14)** | Reception date, acceptance date and delivery date of each case, and its due date. | Evolution of the case volume, the average production time and the percentage of on-time deliveries, by week or by month (last 12 periods). | Planning capacity and staff when the volume grows, and detecting when production starts to slow down or miss due dates. |
| **Production Stage Analytics (FR-37)** | Recorded stage changes of every case (stage, date), filtered by service type and date range. | Average time that the cases spend in each production stage, highlighting the slowest one. | Which stage to improve first (the bottleneck) and for which type of service. |
| **Technician Workload (FR-29)** | Technician assignments and the status of the assigned cases. | Active cases of each technician, cases completed in the last 30 days, technicians without work and the one with the highest workload. | Which technician should receive the next case, balancing the work of the team. |
| **Material Consumption Analytics (FR-38)** | Material consumption per case, current stock and reorder level of each material. | Weekly consumption of each material, average consumption per type of service and estimated days until each material reaches its reorder level. | When to buy each material and how much, before production stops for lack of stock. |
| **Delivery Calendar (FR-34)** | Due date and status of the cases the user can see. | Deliveries planned per day, highlighting the overdue and the delivered cases. | Planning the deliveries of the coming days and attending the overdue cases first. |

#### 1.3. Project Requirements

All the functional requirements of Deliverable 1, rewritten in the requirements format used in the backlog, with their development status. The two requirements added during Sprint 4 (FR-37 and FR-38) are at the end of the table.

| Requirement Identifier | Requirement Description | Developed (Yes / No) | Sprint | Responsible Team Member |
|---|---|---|---|---|
| FR-01 | **Dental Case Management (Must).** WHEN a dental clinic submits a new treatment request THE DentiFlow system SHALL register the dental case with its clinic, laboratory, service type, description and due date, and keep it updated throughout its lifecycle. | Yes | 1 | Samuel Salazar |
| FR-02 | **Digital Case Files Management (Must).** WHEN a user attaches a file to a dental case THE DentiFlow system SHALL store the file (STL, X-ray, photograph, prescription or supporting document) linked to that case. | Yes | 1 | Samuel Salazar |
| FR-03 | **Production Workflow Management (Must).** WHILE a dental case is in production THE DentiFlow system SHALL record its current workflow stage and its progress percentage. | Yes | 1 | Daniel Villegas |
| FR-04 | **Dental Clinic Management (Must).** WHEN a new dental clinic joins the platform THE DentiFlow system SHALL register the clinic with its NIT and contact information and associate its dental cases. | Yes | 1 | Santiago Meneses |
| FR-05 | **Material Inventory Management (Must).** WHEN an inventory transaction occurs THE DentiFlow system SHALL update the stock of the affected material so it reflects the available quantity. | Yes | 1 | Daniel Villegas |
| FR-08 | **Laboratory Search (Must).** WHEN a clinic or dentist searches for a laboratory THE DentiFlow system SHALL return only the laboratories that match the selected city, service and minimum rating. | Yes | 1 | Juan Fernando Duque |
| FR-15 | **Authentication (Must).** IF a user requests a protected screen without an active session THEN THE DentiFlow system SHALL redirect the user to the login page before granting access. | Yes | 1 | Juan Fernando Duque |
| FR-16 | **User Roles (Must).** WHILE a user performs an operation THE DentiFlow system SHALL enforce the permissions of that user's role (laboratory administrator, receptionist, technician or clinic), rejecting every operation the role does not allow and showing each role only the screens it uses. | Yes | 1 (partial), 4 | Santiago Meneses |
| FR-21 | **Laboratory User Management (Must).** WHEN a laboratory administrator registers a member of the staff THE DentiFlow system SHALL store their personal information, role and account status. | Yes | 2 | Daniel Villegas |
| FR-22 | **Case Status History (Must).** WHEN a dental case changes its production stage THE DentiFlow system SHALL record the previous stage, the new stage, the responsible user and the date of the change. | Yes | 2 | Daniel Villegas |
| FR-23 | **Workflow Stage Configuration (Must).** WHEN a laboratory manager configures the production workflow THE DentiFlow system SHALL store the sequence of stages of that laboratory, independent from the stages of the other laboratories. | Yes | 2 | Juan Fernando Duque |
| FR-24 | **Case File Download (Must).** IF a user requests a file attached to a dental case THEN THE DentiFlow system SHALL allow the download only to the users associated with that case. | Yes | 2 | Juan Fernando Duque |
| FR-06 | **Production Dashboard (Should).** WHEN a laboratory administrator opens the dashboard THE DentiFlow system SHOULD display the pending, in progress and completed cases of the laboratory and their distribution by status. | Yes | 2 | Santiago Meneses |
| FR-07 | **Operational Reports (Should).** WHEN a user requests operational data THE DentiFlow system SHOULD generate the production report and the case status report, filtered by date range and status. | Yes | 2 | Santiago Meneses |
| FR-09 | **Technician Assignment (Should).** WHEN a laboratory accepts a dental case THE DentiFlow system SHOULD allow assigning a technician to it and display that technician in the case detail. | Yes | 2 | Samuel Salazar |
| FR-10 | **Case Tracking (Should).** WHILE a dental case is in production THE DentiFlow system SHOULD display its current stage and progress to the users involved in the case. | Yes | 2 | Samuel Salazar |
| FR-11 | **Production Timeline (Should).** WHEN a user reviews a dental case THE DentiFlow system SHOULD display the production timeline ordered by date, with the responsible user and the time elapsed between events. | Yes | 3 | Samuel Salazar |
| FR-12 | **Notifications (Should).** AS SOON AS a dental case changes its status or a material reaches its reorder level THE DentiFlow system SHOULD notify each user involved, identifying the affected case or material and its new state. | Yes | 4 | Juan Fernando Duque |
| FR-13 | **Material Tracking (Should).** WHEN production consumes materials THE DentiFlow system SHOULD record each consumption linked to its dental case and discount it from the stock. | Yes | 3 | Juan Fernando Duque |
| FR-14 | **Laboratory Analytics (Should).** IF a laboratory manager requests analytical metrics THEN THE DentiFlow system SHOULD display the evolution of the case volume, the average production time and the on-time delivery percentage, grouped by week or by month and restricted to the data of that laboratory. | Yes | 4 | Santiago Meneses |
| FR-25 | **Case Search (Should).** IF a user needs to locate a specific dental case THEN THE DentiFlow system SHOULD search the cases by case number, clinic and requester, returning only the cases that user is authorized to see. | Yes | 3 | Santiago Meneses |
| FR-26 | **Case Filtering (Should).** IF a user filters the dental case list THEN THE DentiFlow system SHOULD display only the cases that satisfy the selected status, service type and due date range. | Yes | 3 | Santiago Meneses |
| FR-27 | **Delivery Registration (Should).** WHEN a completed dental case is delivered THE DentiFlow system SHOULD record the delivery date, the destination clinic and the user who registered it. | Yes | 3 | Samuel Salazar |
| FR-28 | **Inventory Alerts (Should).** IF a material reaches its reorder level THEN THE DentiFlow system SHOULD open a stock alert that identifies the affected material. | Yes | 3 | Juan Fernando Duque |
| FR-29 | **Technician Workload (Should).** WHILE a laboratory manager assigns a technician to a dental case THE DentiFlow system SHOULD display the workload of each technician of the laboratory, showing their active cases and the cases they completed in the last 30 days. | Yes | 4 | Samuel Salazar |
| FR-17 | **Internal Chat (Could).** WHEN users of a clinic and a laboratory need to communicate THE DentiFlow system COULD transmit internal messages associated with the corresponding dental case. | No | — | — |
| FR-30 | **Case Comments (Could).** WHEN a user adds information to a dental case THE DentiFlow system COULD record the comment with its author and creation date. | No | — | — |
| FR-31 | **File Preview (Could).** WHEN a user selects a digital case file THE DentiFlow system COULD display a preview of the file without downloading it. | No | — | — |
| FR-32 | **Favorite Cases (Could).** WHEN a user marks a dental case as a favorite THE DentiFlow system COULD keep it in a list associated with that user. | No | — | — |
| FR-33 | **Report Export (Could).** WHEN a user requests an operational report THE DentiFlow system COULD export it to a file that preserves the displayed information. | Yes (CSV, built together with FR-07) | 2 | Santiago Meneses |
| FR-34 | **Delivery Calendar (Could).** IF a user wants to plan the upcoming deliveries THEN THE DentiFlow system COULD display a monthly calendar of the dental cases placed on their due date, highlighting the overdue cases and restricted to the cases that user is authorized to see. | Yes | 4 | Santiago Meneses |
| FR-35 | **Email Notifications (Could).** WHEN a dental case reaches a completed status THE DentiFlow system COULD send an email that identifies the corresponding case. | No | — | — |
| FR-36 | **Case Archive (Could).** WHEN a dental case is completed THE DentiFlow system COULD archive it, keeping it available for consultation. | No | — | — |
| FR-18 | **Billing (Won't).** THE DentiFlow system WON'T include billing and invoicing features in this release. | No (out of scope) | — | — |
| FR-19 | **Multi-tenant Support (Won't).** THE DentiFlow system WON'T support several independent organizations within the same deployment in this release. | No (out of scope) | — | — |
| FR-20 | **AI Quality Assistant (Won't).** THE DentiFlow system WON'T include AI-based quality inspection in this release. | No (out of scope) | — | — |
| FR-37 | **Production Stage Analytics (Should) — new.** IF a laboratory manager wants to identify production bottlenecks THEN THE DentiFlow system SHOULD display the average time that the cases spend in each production stage, computed from the recorded stage changes and filtered by service type and date range. | Yes | 4 | Samuel Salazar |
| FR-38 | **Material Consumption Analytics (Should) — new.** IF a laboratory manager reviews the use of materials THEN THE DentiFlow system SHOULD display the weekly consumption of each material, the average consumption per type of service and the estimated days until each material reaches its reorder level. | Yes | 4 | Juan Fernando Duque |

**Summary:** all 12 Must Have and all 13 Should Have requirements were developed, plus the two new Should Have requirements (FR-37 and FR-38) and two Could Have requirements (FR-33 and FR-34). Daniel Villegas left the course during Sprint 3; his pending requirements (FR-12 and FR-14) were reassigned to Juan Fernando Duque and Santiago Meneses.

#### 1.4. Deployment Validation

<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/12188fa0-a194-498c-b952-ab0d2858cf74" />

- **Deployment URL:** http://`[IP_O_DOMINIO](http://54.175.181.235)`
- **Screenshot of the deployed application:** `ARRASTRAR AQUÍ LA CAPTURA DE LA APP DESPLEGADA`
- **Deployment limitations:**
  - The application runs on an AWS Academy Learner Lab instance. The lab session stops the instance when it ends, so the application is only available while a session is active.
  - The application is served over HTTP, without a domain or an SSL certificate.
  - The database (SQLite) and the uploaded files are stored on the disk of the instance, without automatic backups.

---

### 2. System design

#### 2.1. Deployment View

> ⚠️ **COMPLETAR CON EL DESPLIEGUE** — diagrama y versiones según lo que quede montado en EC2.

`ARRASTRAR AQUÍ EL DIAGRAMA DE DESPLIEGUE`

| Node | Technology | Version |
|---|---|---|
| Client | Web browser (Chrome, Edge, Firefox, Safari), Bootstrap 5.3.3, Font Awesome 6.5.2, Chart.js 4.4.7 | Current versions |
| Application server | AWS EC2 instance, `SISTEMA OPERATIVO` with Python `VERSIÓN` and Django 5.2.16 | `COMPLETAR` |
| Database | SQLite, stored as a file on the instance | 3 |
| File storage | Disk of the instance (`media/` folder) | — |

#### 2.2. Implementation View

`ARRASTRAR AQUÍ DentiFlow-DiagramaComponentes-Sprint4.png`

**Architecture.** DentiFlow is a Django web application organized in eleven components, one per Django app. Each component is split in layers: `urls.py` and `views.py` receive the request and render the screen, `forms.py` validates the input, `services.py` holds the business rules, `permissions.py` decides who can do what, `selectors.py` holds the queries and `models.py` defines the data. Since Sprint 4 every request goes through two middlewares: Django's `LoginRequiredMiddleware`, which requires an active session, and DentiFlow's `RoleAccessMiddleware`, which checks the role of the user before the screen opens (FR-16).

In the diagram each lollipop is a view with its route in `urls.py`, named as in the code, and each dashed arrow goes from the functionality that needs something to the functionality it requires. The orange elements are new in Sprint 4.

| Component | Responsibility | Requirements |
|---|---|---|
| `accounts` | Login and logout, the table of permissions of each role, the role middleware and the menu of each role. | FR-15, FR-16 |
| `common` | Home page: sends each user to the start screen of their role. | FR-16 |
| `clinics` | Registration of dental clinics, their user accounts and the clinic view of its cases. | FR-04 |
| `laboratories` | Laboratories, laboratory search, authorized users and technicians. | FR-08 |
| `users` | Registration of the laboratory staff with their role and account status. | FR-21 |
| `dental_cases` | Dental cases: registration, acceptance or rejection, technician assignment, search and filters, completion and delivery, dashboard, technician workload and delivery calendar. | FR-01, FR-06, FR-09, FR-25, FR-26, FR-27, FR-29, FR-34 |
| `documents` | Files attached to a case: upload, list, download and deletion. | FR-02, FR-24 |
| `workflow` | Production stages of each laboratory, stage changes with their history, case tracking, timeline and stage analytics. | FR-03, FR-10, FR-11, FR-22, FR-23, FR-37 |
| `inventory` | Materials, stock, consumption per case, stock alerts and consumption analytics. | FR-05, FR-13, FR-28, FR-38 |
| `reports` | Operational reports with CSV export and laboratory analytics. | FR-07, FR-14, FR-33 |
| `notifications` | Notifications of case status changes and stock alerts, and marking them as read. | FR-12 |

#### 2.3. Data Model

`ARRASTRAR AQUÍ DentiFlow-ModeloDatos-Sprint4.png`

The data model is relational and is managed by Django's ORM over SQLite. Each table is drawn inside the component (Django app) it belongs to; the tables with a thick border were created or modified in Sprint 4.

| Component | Tables |
|---|---|
| `accounts` | `User` (Django's `django.contrib.auth` user table, used by the `accounts` component for login and roles) |
| `users` | `LaboratoryUser` (now linked to its `User` account and its `Laboratory`, FR-16) |
| `clinics` | `Clinic`, `clinic_users` (new: accounts that belong to each clinic, FR-16) |
| `laboratories` | `Laboratory`, `laboratory_authorized_users`, `laboratory_technicians` |
| `dental_cases` | `DentalCase`, `TechnicianAssignment`, `DeliveryRegistration`, `DentalCaseFile` |
| `documents` | `CaseFile` |
| `workflow` | `Workflow`, `WorkflowUpdate`, `WorkflowStage` |
| `inventory` | `Material`, `MaterialConsumption`, `StockAlert` |
| `notifications` | `Notification` (new, FR-12) |

---

### 3. Usability analysis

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

---

### 4. Repository

**Repository:** https://github.com/ssalazaro8/DentiFlow

Every member works on a personal branch (`santiago`, `salazar`, `Duque`) and integrates into `main` through pull requests. Commit messages follow the format `type: description (requirement)`, for example `feat: delivery calendar (FR-34)` or `fix: apply roles to stage analytics and technician workload (FR-16)`, so each commit states the requirement it develops.

The [README](https://github.com/ssalazaro8/DentiFlow#readme) explains:

**Libraries to install before running the program** (listed in `requirements.txt`):

| Library | Version |
|---|---|
| Python | 3.11 or later |
| Django | 5.2.16 |
| asgiref | 3.12.1 |
| sqlparse | 0.5.5 |
| tzdata | 2026.3 |

**Commands to install the libraries:**

```bash
git clone https://github.com/ssalazaro8/DentiFlow.git
cd DentiFlow
python -m venv .venv
source .venv/bin/activate          # On Windows: .\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

**Commands to run the program:**

```bash
python manage.py migrate           # creates or updates the database
python manage.py createsuperuser   # creates the first administrator
python manage.py seed_demo         # optional: loads 12 weeks of demo data
python manage.py runserver         # http://127.0.0.1:8000 (add a port to change it, e.g. runserver 8080)
```

`seed_demo` accepts `--laboratory "<name>"` to choose the laboratory, `--password <password>` to also create demo accounts for each role, and `--reset` to load the demo data again.

---

### 5. Executive Project Infographic

`ARRASTRAR AQUÍ LA INFOGRAFÍA`

---

### 6. Limitations and Future Work

#### 6.1. Technical Limitations

- **SQLite database.** It is simple to deploy, but it allows only one write at a time, so it would not support many laboratories working simultaneously. A production version should move to PostgreSQL.
- **Single server without backups.** The application, the database and the uploaded files live on one EC2 instance. If the instance is lost, the data is lost; there are no automatic backups yet (requirement DR08 of Deliverable 1).
- **Temporary environment.** The AWS Academy Learner Lab stops the instance at the end of each session, so the application is not available all the time.
- **HTTP without encryption.** The application is served over HTTP without a certificate, so the data is not encrypted in transit, which Deliverable 1 required for clinical data.
- **Time zone in UTC.** The dates are computed in UTC, so a case registered after 7 p.m. in Colombia counts for the next day in the analytics. Setting the time zone to `America/Bogota` solves it.
- **Approximate completion date.** The cases do not store the exact date in which they were completed, so the turnaround of the operational reports (FR-07) and the completed cases of the technician workload (FR-29) use the date of the last update of the case.

#### 6.2. Functional Limitations

- **No patient records.** The patient information is written in the description of the case; there is no patient entity, so the cases of one patient cannot be grouped or searched.
- **Shared inventory.** The materials are not linked to a laboratory, so all the laboratories share the same inventory and the same stock alerts.
- **Clinic accounts are created by the administrator.** A clinic cannot sign up by itself: its accounts are created and linked to the clinic from the Django administration site.
- **In-app notifications only.** The notifications appear inside DentiFlow; nobody is warned by email or on their phone.
- **Laboratory search without availability.** The search filters by city, service and rating, but not by the current capacity of each laboratory.
- **Interface only in English.** The users of the target market speak Spanish.

#### 6.3. Planned but Not Completed

- **Internal Chat (FR-17).** Communication between the clinic and the laboratory still depends on notifications and on the information of the case.
- **Case Comments (FR-30).** Only the stage changes accept a comment; there are no free comments on a case.
- **File Preview (FR-31).** STL files and X-rays have to be downloaded to be viewed.
- **Favorite Cases (FR-32), Email Notifications (FR-35) and Case Archive (FR-36).** Could Have requirements that were left out to prioritize the Must and Should Have requirements.
- **Two usability improvements** found in the usability analysis (section 3): the message for users without access to any laboratory and the hint that explains when a technician can be assigned.

#### 6.4. Future Enhancements

- **Billing (FR-18).** Invoices generated from the delivered cases, so the laboratory can charge from the same platform.
- **Multi-tenant SaaS (FR-19).** Each laboratory as an independent organization with its own users, inventory and configuration, which turns DentiFlow into the SaaS of the vision.
- **Email and WhatsApp notifications.** Warn the clinic when its case is delivered or delayed, without having to open the application.
- **3D preview of STL files** inside the case, so the technician and the dentist review the design without external software.
- **Predictive analytics.** Use the history of production times to estimate the delivery date of each new case and warn early about the cases that will be late.
- **AI Quality Assistant (FR-20).** Review the photographs of the finished work to detect defects before the delivery.

---

### 7. Project Management

#### 7.1. Backlog

The full backlog is managed in the [GitHub Project of DentiFlow](https://github.com/ssalazaro8/DentiFlow/issues), one issue per requirement with its priority, requirement, tasks, responsible member and sprint label. The Sprint 4 backlog is:

| ID | Requirement | Acceptance Criteria | Status | Tasks | Responsible |
|---|---|---|---|---|---|
| [FR-16](https://github.com/ssalazaro8/DentiFlow/issues/60) | **User Roles (Must).** WHILE a user performs an operation THE DentiFlow system SHALL enforce the permissions of that user's role, rejecting every operation the role does not allow and showing each role only the screens it uses. | Each role only sees and opens its own screens; any other operation answers "access denied". Each role starts on its own page. A clinic only sees its own cases. | Done | Link each user to their laboratory or clinic · Validate the role on every screen · Give each role its home page and menu | Santiago Meneses |
| [FR-14](https://github.com/ssalazaro8/DentiFlow/issues/46) | **Laboratory Analytics (Should).** IF a laboratory manager requests analytical metrics THEN THE DentiFlow system SHOULD display the evolution of the case volume, the average production time and the on-time delivery percentage, grouped by week or by month. | The three indicators are shown in charts for the last 12 weeks or months. Only the data of the manager's laboratory is used. A message appears when there is not enough data. | Done | Compute the three indicators per period · Display them in charts by week or month · Message when there is not enough data | Santiago Meneses |
| [FR-34](https://github.com/ssalazaro8/DentiFlow/issues/56) | **Delivery Calendar (Could).** IF a user wants to plan the upcoming deliveries THEN THE DentiFlow system COULD display a monthly calendar of the dental cases placed on their due date, highlighting the overdue cases. | Each case appears on its due date; overdue cases in red and delivered cases crossed out. The user can move between months and open each case. Only the cases the user can see are shown. | Done | Build the monthly calendar · Highlight overdue and delivered cases and move between months · Open the case from the calendar | Santiago Meneses |
| [FR-37](https://github.com/ssalazaro8/DentiFlow/issues/57) | **Production Stage Analytics (Should).** IF a laboratory manager wants to identify production bottlenecks THEN THE DentiFlow system SHOULD display the average time that the cases spend in each production stage. | The average time per stage is computed from the stage changes and shown in a chart, highlighting the slowest stage. It can be filtered by service type and date range. | Done | Compute the time per stage · Chart highlighting the slowest stage · Filters by service and dates | Samuel Salazar |
| [FR-29](https://github.com/ssalazaro8/DentiFlow/issues/58) | **Technician Workload (Should).** WHILE a laboratory manager assigns a technician to a dental case THE DentiFlow system SHOULD display the workload of each technician of the laboratory. | The assignment screen shows the active cases and the cases completed in the last 30 days of each technician, highlighting the ones without work and the busiest one. | Done | Compute the workload of each technician · Show it in the assignment screen · Highlight idle and busiest technicians | Samuel Salazar |
| [FR-12](https://github.com/ssalazaro8/DentiFlow/issues/45) | **Notifications (Should).** AS SOON AS a dental case changes its status or a material reaches its reorder level THE DentiFlow system SHOULD notify each user involved. | A notification is created on every status change and on every new stock alert, identifying the case or material. The user sees the pending ones and can mark them as read. | Done | Create the notification record · Generate it automatically · List and mark as read | Juan Fernando Duque |
| [FR-38](https://github.com/ssalazaro8/DentiFlow/issues/59) | **Material Consumption Analytics (Should).** IF a laboratory manager reviews the use of materials THEN THE DentiFlow system SHOULD display the weekly consumption of each material, the average consumption per service type and the estimated days until the reorder level. | The three results are shown in charts; the days until the reorder level use the average daily consumption of the last 30 days. A message appears when a material has no recorded consumption. | Done | Compute weekly consumption and average per service · Estimate days until reorder level · Charts and empty-data messages | Juan Fernando Duque |

The backlog of the previous sprints (Sprints 1 to 3) is in the closed issues of the repository and in the deliverables of this wiki.

#### 7.2. Weekly Meetings

The weekly meetings are recorded in the [Meetings](https://github.com/ssalazaro8/DentiFlow/wiki/Meetings) page of this wiki. In each one, every member answers what they did last week, what they will do this week and which obstacles they found.

| Week | Sprint |
|---|---|
| 22/07 - 28/07 · 29/07 - 04/08 · 05/08 - 11/08 | Sprint 1 |
| 12/08 - 18/08 · 19/08 - 25/08 · 26/08 - 01/09 · 02/09 - 08/09 | Sprint 2 |
| 09/09 - 15/09 · 16/09 - 21/09 · 22/09 - 28/09 · 29/09 - 04/10 · 05/10 - 13/10 | Sprint 3 |
| 14/10 - 20/10 · 19/10 - 26/10 · 26/10 - 02/11 | Sprint 4 |

The feedback of the professor in each Sprint Review was taken as the input for the following sprint. For example, the review of Deliverable 3 asked to avoid crossings in the component diagram and to show the component of each table in the data model; both changes are in sections 2.2 and 2.3.

#### 7.3. Retrospective

> ⚠️ **CONFIRMAR CON EL EQUIPO DESPUÉS DE LA SPRINT REVIEW** — borrador basado en lo que pasó en el Sprint 4.

**Sprint 4**

- **What should we continue to do? (best practices)**
  - Writing each requirement as an issue with its tasks before starting, so everybody knew what "done" meant.
  - Working on personal branches and integrating through pull requests, reviewing the conflicts before merging.
  - Writing automated tests for each requirement: the project reached 192 tests, which let us integrate the work of three people without breaking what already worked.
  - Loading realistic demo data (`seed_demo`), which made the analytics features meaningful in the demo.
- **What should we start doing? (process improvements)**
  - Merging the changes that affect the whole application (such as the user roles) at the beginning of the sprint, so the other features are built on top of them.
  - Integrating more often during the sprint instead of near the end, to keep the conflicts small.
  - Closing the issue of a requirement in the same pull request that completes it (`Closes #n`).
  - Running usability tests earlier, while there is still time to implement every improvement found.
- **What should we stop doing? (process problems and bottlenecks)**
  - Leaving the deployment for the end of the project.
  - Merging pull requests before checking them against the latest version of `main`.

---

### 8. Sprint Review

The review is presented in class over the deployed application.

- **Pitch:** `NOMBRE DEL INTEGRANTE`
- **Demo by member:**
  - **Santiago Meneses** — FR-16 User Roles (the same case seen by the administrator, the technician and the clinic), FR-14 Laboratory Analytics and FR-34 Delivery Calendar.
  - **Samuel Salazar** — FR-37 Production Stage Analytics and FR-29 Technician Workload.
  - **Juan Fernando Duque** — FR-12 Notifications and FR-38 Material Consumption Analytics.
