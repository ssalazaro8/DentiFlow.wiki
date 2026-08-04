1. Introduction
1.1 Product perspective

DentFlow is a standalone, multi-tenant, cloud-based web SaaS platform. It is not a component of a larger pre-existing system; it replaces informal, ad-hoc tools (WhatsApp, phone calls, spreadsheets, and paper forms) currently used by dental laboratories, dental clinics, and dentists to coordinate lab case orders.

a) System interfaces: DentFlow operates as an independent system exposing a web application and a REST API. It integrates with external file storage for large clinical files (X-rays, STL 3D scans) and with a transactional email/SMS gateway for notifications.

b) User interfaces: A responsive web interface accessible from desktop and tablet browsers, with role-based views for laboratory staff, technicians, lab managers, dentists, and dental assistants.

c) Hardware interfaces: No specialized hardware is required. Users access DentFlow through standard desktop computers or tablets with a modern web browser and an internet connection. Optional interfaces with intraoral scanners or imaging equipment (for direct STL/X-ray export) are out of scope for the first release.

d) Software interfaces: Integration with a third-party payment gateway for billing, an email/SMS provider for notifications, and cloud object storage for file uploads (X-rays, STL files).

e) Communications interfaces: All communication occurs over HTTPS using RESTful APIs; real-time features (chat, live case timeline updates) use WebSocket connections.

f) Memory: File storage capacity must scale elastically to accommodate high-resolution imaging and 3D model files (STL) without fixed local storage limits on the client or server.

g) Operations: The system is expected to run continuously (24/7 availability) since laboratories and clinics may operate across different shifts and time zones.

h) Site adaptation requirements: Each dental laboratory (tenant) can configure its own workflow stages, service catalog, and user roles without requiring code changes, supporting the multi-tenant nature of the platform.

1.2 Product functions

DentFlow centralizes the operation of a dental laboratory and its clinic clients through the following high-level functions:

User authentication and role-based access control.
Creation, assignment, and tracking of laboratory orders/cases from request to delivery.
Patient record management linked to laboratory cases.
Secure upload, storage, and retrieval of clinical files (X-rays, STL scans).
Real-time case timeline and status tracking.
Assignment and reassignment of technicians to cases.
Configurable workflow management per laboratory.
Internal chat and notifications between clinics, dentists, and laboratory staff.
Inventory and dental material tracking, linked to case material consumption.
Customer (clinic/dentist) account management.
Billing and invoicing for laboratory services.
Operational dashboards, reports, and analytics on turnaround time and productivity.
Multi-tenant data isolation across different laboratories.
AI-assisted preliminary quality review of uploaded clinical files.
1.3 User characteristics

Primary users — Dental Laboratories, Dental Technicians, Lab Managers: Technical/manual professionals with deep domain expertise in prosthodontics and lab production processes, but generally moderate computer literacy. They require an interface with low navigation complexity, minimal typing, and clear visual status indicators, since they operate the system throughout a busy production day, often on shared tablets or desktops at production stations.

Secondary users — Dental Clinics, Dentists, Dental Assistants: Healthcare professionals with basic-to-moderate computer literacy who interact with the system primarily to place orders, upload clinical files, track case status, and communicate with the laboratory. They value speed and clarity over configurability, and may access the system from clinic desktops or personal devices between patient appointments.

Lab Managers (administrative role): Users responsible for configuring workflows, users, inventory, and reviewing analytics; assumed to have higher administrative/business literacy.

No user group is assumed to have specific accessibility needs identified at this stage, but the interface should follow general web accessibility good practices given the mixed technical background of users.

1.4 Limitations

a) Regulatory policies: The system must comply with Colombian personal-data-protection regulation (Ley 1581 de 2012 - Habeas Data) given that it stores clinical and personal patient information.

b) Hardware limitations: Upload speed and device storage of end users may constrain the maximum size of STL/X-ray files that can be practically uploaded.

c) Interfaces to other applications: Integration with third-party accounting/ERP systems used by some laboratories is not included in the first release.

d) Parallel operation: During adoption, some clinics may continue using WhatsApp or paper forms in parallel with DentFlow, which may create temporary duplicate or inconsistent records that the system does not attempt to reconcile automatically.

e) Audit functions: All create/update/delete actions on cases, patient records, and billing must be logged for traceability.

f) Control functions: Role-based permissions must restrict which user types can create, edit, approve, or delete case and billing records.

g) Signal handshake protocols: Not applicable; the system does not interface with industrial control signals.

h) Quality requirements: The system must maintain high availability given that laboratories depend on it for daily production coordination.

i) Criticality of the application: High — a failure or data loss could interrupt active dental case production and affect patient treatment timelines.

j) Safety and security considerations: Clinical files and patient data must be encrypted in transit and at rest; access must be restricted by authenticated role.

k) Physical/mental considerations: None identified beyond general usability for users working under time pressure in a production environment.

2. Specific requirements

Requirement codes: FR = Functional Requirement, UR = Usability Requirement, DR = Logical Database Requirement.

2.1 Functions (Functional Requirements)

(Team of 4 students → minimum 36 functional requirements. 40 are defined below.)

Authentication & User Management

FR01 — THE DentFlow system SHALL provide the user WITH THE ABILITY TO register an account using a valid email and password. Validation criteria: An account is created only if the email is unique and the password meets the defined complexity policy.
FR02 — THE DentFlow system SHALL provide the user WITH THE ABILITY TO log in using registered credentials. Validation criteria: Access is granted only when the provided email and password match a stored account.
FR03 — IF a user requests a password reset, THEN THE DentFlow system SHALL provide the user WITH THE ABILITY TO reset the password through a time-limited verification link. Validation criteria: The reset link expires after 30 minutes and can be used only once.
FR04 — THE DentFlow system SHALL provide the administrator WITH THE ABILITY TO assign one role, among laboratory technician, lab manager, dentist, dental assistant, or clinic administrator, to each user account. Validation criteria: Every active account has exactly one assigned role at all times.
FR05 — WHILE a user session is inactive for more than 30 minutes, THE DentFlow system SHALL terminate the session automatically. Validation criteria: An inactive session cannot be used to perform any action after the timeout period.
FR06 — THE DentFlow system SHALL provide the user WITH THE ABILITY TO update their own profile information. Validation criteria: Updated profile data is persisted and reflected immediately in the user interface.

Order / Case Management

FR07 — THE DentFlow system SHALL provide the dentist WITH THE ABILITY TO create a new laboratory order specifying patient, service type, and due date. Validation criteria: An order cannot be created without patient, service type, and due date populated.
FR08 — THE DentFlow system SHALL provide the lab manager WITH THE ABILITY TO assign a submitted order to a laboratory technician. Validation criteria: An order shows exactly one assigned technician after assignment.
FR09 — THE DentFlow system SHALL provide the technician WITH THE ABILITY TO update the production status of an assigned order. Validation criteria: Status changes are restricted to the predefined workflow stage sequence for that order type.
FR10 — THE DentFlow system SHALL provide the dentist WITH THE ABILITY TO view the current status of any order they submitted. Validation criteria: The displayed status matches the latest status recorded in the system.
FR11 — THE DentFlow system SHALL provide the lab manager WITH THE ABILITY TO cancel an order that has not yet entered production. Validation criteria: Orders already in a production stage cannot be cancelled directly.
FR12 — THE DentFlow system SHALL provide the dentist WITH THE ABILITY TO view the history of all orders submitted to a given laboratory. Validation criteria: The order history list includes all past orders regardless of current status.
FR13 — THE DentFlow system SHALL provide the lab manager WITH THE ABILITY TO edit the due date of an existing order before it is marked as completed. Validation criteria: The system rejects edits to due date on orders already marked "delivered."

Patient Records

FR14 — THE DentFlow system SHALL provide the dentist WITH THE ABILITY TO create a patient record containing name, identification number, and date of birth. Validation criteria: A patient record cannot be saved without a unique identification number.
FR15 — THE DentFlow system SHALL provide the dentist WITH THE ABILITY TO update an existing patient record. Validation criteria: Changes are persisted and the record's last-modified timestamp is updated.
FR16 — THE DentFlow system SHALL provide the dentist WITH THE ABILITY TO search for a patient record by name or identification number. Validation criteria: Search returns all matching records within 2 seconds for a database of up to 50,000 patients.
FR17 — THE DentFlow system SHALL provide the dentist WITH THE ABILITY TO link one or more orders to a specific patient record. Validation criteria: Every order is associated with exactly one patient record.

File Management

FR18 — THE DentFlow system SHALL provide the dentist WITH THE ABILITY TO upload X-ray images and STL files to an order. Validation criteria: Files are accepted only in the supported formats (JPEG, PNG, DICOM, STL) and up to 200 MB per file.
FR19 — THE DentFlow system SHALL provide the technician WITH THE ABILITY TO view and download files attached to an assigned order. Validation criteria: Only users associated with the order (as dentist, technician, or lab manager) can access its files.
FR20 — THE DentFlow system SHALL provide the dentist WITH THE ABILITY TO delete a file they uploaded before the order enters production. Validation criteria: File deletion is blocked once the order has moved to a production stage.
FR21 — IF an uploaded file does not match a supported format, THEN THE DentFlow system SHALL reject the upload and notify the user of the error. Validation criteria: No file of an unsupported format is stored in the system.

Case Tracking & Workflow

FR22 — THE DentFlow system SHALL provide the dentist WITH THE ABILITY TO view a real-time timeline of all stage changes for an order. Validation criteria: Each stage change entry displays a timestamp and the user who performed it.
FR23 — WHILE an order changes workflow stage, THE DentFlow system SHALL update the order's timeline entry within 5 seconds. Validation criteria: The new stage is visible to all authorized viewers without requiring a manual page refresh.
FR24 — THE DentFlow system SHALL provide the lab manager WITH THE ABILITY TO define the sequence of workflow stages used by their laboratory. Validation criteria: Each laboratory's workflow configuration is independent from other laboratories.
FR25 — THE DentFlow system SHALL provide the lab manager WITH THE ABILITY TO reassign an order from one technician to another. Validation criteria: The order's assignment history retains a record of all previous technicians.
FR26 — THE DentFlow system SHALL provide the technician WITH THE ABILITY TO move an order from one workflow stage to the next defined stage. Validation criteria: An order cannot skip a stage defined in the laboratory's configured workflow sequence.

Communication

FR27 — THE DentFlow system SHALL provide the dentist WITH THE ABILITY TO send a chat message to the laboratory staff assigned to their order. Validation criteria: Messages are delivered and visible to the recipient within 5 seconds under normal network conditions.
FR28 — THE DentFlow system SHALL provide the user WITH THE ABILITY TO attach a file to a chat message. Validation criteria: Attached files follow the same format and size validation as order file uploads.
FR29 — IF an order's status changes, THEN THE DentFlow system SHALL send a notification to the dentist who submitted the order. Validation criteria: A notification is generated for every status change event without omission.
FR30 — THE DentFlow system SHALL provide the user WITH THE ABILITY TO configure which event types trigger a notification. Validation criteria: Disabled notification types are not sent to that user.

Inventory & Materials

FR31 — THE DentFlow system SHALL provide the lab manager WITH THE ABILITY TO register a new inventory item with name, unit, and quantity on hand. Validation criteria: An inventory item cannot be registered with a negative quantity.
FR32 — THE DentFlow system SHALL provide the lab manager WITH THE ABILITY TO update the stock quantity of an inventory item. Validation criteria: Stock updates are reflected immediately in the inventory view.
FR33 — IF an inventory item's stock falls below its defined minimum threshold, THEN THE DentFlow system SHALL notify the lab manager. Validation criteria: A low-stock alert is generated the first time the threshold is crossed, not repeatedly for the same event.
FR34 — THE DentFlow system SHALL provide the technician WITH THE ABILITY TO record material consumption against a specific order. Validation criteria: Recorded material consumption automatically decreases the corresponding inventory item's stock.

Customer & Billing

FR35 — THE DentFlow system SHALL provide the lab manager WITH THE ABILITY TO register a new customer account for a clinic or independent dentist. Validation criteria: A customer account cannot be created without a valid tax/identification number.
FR36 — THE DentFlow system SHALL provide the lab manager WITH THE ABILITY TO update customer account information. Validation criteria: Updated information is reflected in all future orders linked to that customer.
FR37 — THE DentFlow system SHALL provide the lab manager WITH THE ABILITY TO generate an invoice for one or more completed orders belonging to a customer. Validation criteria: An invoice total equals the sum of the billed amounts of the included orders.
FR38 — THE DentFlow system SHALL provide the lab manager WITH THE ABILITY TO record a payment against an issued invoice. Validation criteria: An invoice's balance decreases by exactly the recorded payment amount.

Reporting & Platform

FR39 — THE DentFlow system SHALL provide the lab manager WITH THE ABILITY TO generate a report of average case turnaround time over a selected date range. Validation criteria: The report's calculated average matches the underlying order timeline data for the same period.
FR40 — THE DentFlow system SHALL isolate all order, patient, inventory, and billing data BETWEEN different laboratory tenants. Validation criteria: A user belonging to one laboratory tenant cannot query or view data belonging to another tenant.
2.2 Usability requirements

(Team of 4 students → minimum 8 usability requirements. 8 are defined below.)

UR01 — A first-time dentist user SHALL be able to create and submit a new laboratory order in 5 minutes or less without external assistance.
UR02 — At least 90% of participants in a usability test SHALL successfully upload an X-ray or STL file to an order on their first attempt.
UR03 — The order status and workflow stage SHALL be identifiable by the user within 3 seconds of viewing the order screen, measured through a usability test with representative users.
UR04 — The system's core screens (order creation, case tracking, chat) SHALL render correctly and remain fully operable on screen widths from 768px (tablet) to 1920px (desktop).
UR05 — Users SHALL require no more than 3 clicks to navigate from the main dashboard to any active order's detail view.
UR06 — In a post-task survey using a 5-point satisfaction scale, users SHALL report an average satisfaction score of at least 4.0 for the order creation workflow.
UR07 — The system SHALL display an inline, specific error message (not a generic error) for every input validation failure across all forms.
UR08 — A new laboratory technician SHALL be able to update an order's workflow stage without consulting documentation, verified with a task success rate of at least 85% in usability testing.
2.3 Logical database requirements

(Team of 4 students → minimum 8 logical database requirements. 8 are defined below.)

DR01 — The database SHALL maintain distinct entities for Users, Roles, Laboratories (Tenants), Customers, Patients, Orders, Files, Workflow Stages, Chat Messages, Notifications, Inventory Items, Material Consumption, and Invoices, with defined relationships between them (e.g., one Patient has many Orders; one Order has many Files).
DR02 — Patient and order records SHALL be retained for a minimum of 5 years after the last associated activity, in line with typical clinical record-keeping practice, unless a deletion is explicitly requested and authorized.
DR03 — Every Order record SHALL enforce referential integrity to exactly one Patient record and exactly one Customer (clinic) record; deletion of a Patient or Customer with active Orders SHALL be prevented.
DR04 — Order and Timeline data SHALL be optimized for high-frequency read access, since order status is expected to be queried multiple times per minute across active laboratory tenants during business hours.
DR05 — Patient and Order search fields (patient name, identification number, order ID) SHALL be indexed to support search queries returning results within 2 seconds for databases of up to 50,000 patient records.
DR06 — The database SHALL store an immutable audit trail entry for every create, update, and delete operation on Orders, Patients, and Invoices, including the acting user, timestamp, and prior value.
DR07 — All data belonging to a given laboratory tenant SHALL be logically separated (e.g., via tenant identifier scoping) from data belonging to any other tenant, at the database query level.
DR08 — The database SHALL support automated daily backups with a defined recovery point objective (RPO) of 24 hours and be recoverable to a consistent state without loss of referential integrity between related entities.