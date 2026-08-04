# Deliverable 1
## Project definition and Software Requirements Specification

# 1. Introduction

## 1.1 Product Perspective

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

## 1.2 Product Functions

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

## 1.3 User Characteristics

The primary users of DentiFlow are professionals involved in the management, production, and monitoring of dental prosthetic treatments.

Typical users include:

- Laboratory administrators.
- Dental technicians.
- Dental clinic staff.
- Dentists.
- System administrators.

Users are expected to have basic knowledge of web applications and standard computer usage. No advanced technical expertise is required to operate the system.

---

## 1.4 Limitations

| Item | Description |
|------|-------------|
| **Security** | Only the information required for authentication and dental case management is stored. User passwords are securely encrypted before being stored. |
| **Connectivity** | An Internet connection is required to access the application and synchronize information between clinics and laboratories. |
| **Scope** | The MVP focuses on dental case management. Features such as advanced analytics, third-party integrations, and mobile applications are considered future improvements. |
| **Performance** | The system is designed to provide fast response times under normal academic usage conditions. |
| **Platform** | The initial version is available only as a web application. |
| **External integrations** | No integrations with ERP systems, payment gateways, messaging platforms, or external healthcare systems are included in the MVP. |