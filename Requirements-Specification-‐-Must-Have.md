# Functional Requirements - Must Have (M)

## FR-01 – Dental Case Management
**Condition**
When a dental clinic submits a new treatment request.

**System**
DentiFlow

**Priority**
Must Have (M)

**Requirement**
The system **shall** allow users to  register dental cases throughout their lifecycle.

**Object**
Dental Case

**Validity**
Each dental case must store patient information, clinic information, assigned technician, status, due date, and related files.

---

## FR-02 – Digital Case Files Management
**Condition**
When a clinic uploads digital files.

**System**
DentiFlow

**Priority**
Must Have (M)

**Requirement**
The system **shall** store STL files, X-rays, photographs, prescriptions, and supporting documents.

**Object**
Digital Case Files

**Validity**
Uploaded files must link to the corresponding dental case.

---

## FR-03 – Production Workflow Management
**Condition**
When a dental case progresses through production.

**System**
DentiFlow

**Priority**
Must Have (M)

**Requirement**
The system **shall** track the production workflow of every dental case.

**Object**
Production Workflow

**Validity**
Every workflow stage must store its updated status correctly.

---

## FR-04 – Dental Clinic Management
**Condition**
When a new client accesses the system.

**System**
DentiFlow

**Priority**
Must Have (M)

**Requirement**
The system **shall** allow users to register dental clinics.

**Object**
Dental Clinic

**Validity**
Each clinic must maintain complete contact information and associated dental cases.

---

## FR-05 – Material Inventory Management
**Condition**
When inventory transactions occur.

**System**
DentiFlow

**Priority**
Must Have (M)

**Requirement**
The system **shall** allow users to record laboratory inventory.

**Object**
Inventory

**Validity**
Inventory quantities must reflect available stock at all times.

---

## FR-08 – Laboratory Search

Condition

When a clinic or dentist searches for a laboratory.

System

DentiFlow

Priority

Must Have (M)

Requirement

The system shall allow users to search laboratories based on location, rating, services offered, and availability.

Object

Laboratory Search

Validity

Search results must display only laboratories that match the selected filters.



---

## FR-15 – Authentication
**Condition**
When users request access to the application.

**System**
DentiFlow

**Priority**
Must Have (M)

**Requirement**
The system **shall** authenticate users before granting access.

**Object**
Authentication

**Validity**
Only authenticated users must access protected resources.

---

## FR-16 – User Roles
**Condition**
When users perform system operations.

**System**
DentiFlow

**Priority**
Must Have (M)

**Requirement**
The system **shall** enforce permissions based on user roles.

**Object**
User Roles

**Validity**
Permissions must restrict unauthorized operations.


## FR-21 – Laboratory User Management

**Condition**  
When an administrator creates a laboratory account.

**System**  
DentiFlow

**Priority**  
Must Have (M)

**Requirement**  
The system **shall** register laboratory users.

**Object**  
Laboratory User

**Validity**  
Each user must store personal information, assigned role, and account status.

---

## FR-22 – Case Status History

**Condition**  
When a dental case changes status.

**System**  
DentiFlow

**Priority**  
Must Have (M)

**Requirement**  
The system **shall** record case status history.

**Object**  
Case Status History

**Validity**  
Each status change must store the responsible user and timestamp.


## FR-23 – Workflow Stage Configuration

**Condition**  
When a laboratory manager configures the production workflow.

**System**  
DentiFlow

**Priority**  
Must Have (M)

**Requirement**  
The system **shall** store production workflow stage configurations.

**Object**  
Workflow Stages

**Validity**  
Each laboratory's configured stage sequence must remain independent from other laboratories.

---

## FR-24 – Case File Download

**Condition**  
When an authorized user requests a case file.

**System**  
DentiFlow

**Priority**  
Must Have (M)

**Requirement**  
The system **shall** retrieve digital case files.

**Object**  
Digital Case Files

**Validity**  
Only users associated with the dental case must be able to download its files.
