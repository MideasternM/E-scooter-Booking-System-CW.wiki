# Project Summary

## Project Goal

This project aimed to develop and deliver a fully functional simulation of an urban e-scooter rental system application. The core objective was to create a comprehensive platform serving both regular users and system administrators, encompassing essential functionalities such as user registration, scooter Browse, booking, payment, issue reporting, as well as administrative capabilities for managing vehicles, users, bookings, revenue, configurations, and handling reported issues, fulfilling the requirements defined in the `Project Brief`.

## Key Deliverables

The project successfully delivered a web-based application (including user-facing and administrative interfaces) that implements all 25 functional and non-functional requirements defined in the project backlog (`Project Backlog1.docx`). The final product features the following core capabilities:

* **User End:** Complete user account system (registration/login), scooter Browse via map and list views, flexible time-based booking (with extension and cancellation support), simulated online payment processing with e-receipts, comprehensive booking history view, issue reporting with feedback tracking, and rule-based user discount application.
* **Admin End:** A feature-rich dashboard providing a system overview; full management capabilities for scooters (CRUD, status updates), users (viewing, status management), bookings (viewing, cancellation, staff booking for guests), and issues (viewing, prioritization, resolution logging); detailed revenue statistics viewing (by duration/day, including graphical plots); and dynamic pricing configuration.
* **Non-Functional:** Implemented a responsive user interface design, considered basic accessibility (e.g., light/dark mode), ensured security related to user accounts (considering stored payment info implications), and supported concurrent usage by multiple clients.

## Technology Stack & Tools

* **Architecture:** Client-Server Architecture.
* **Frontend:** Primarily built using the **Vue.js** framework for user and admin interfaces, incorporating the **Element Plus** UI library for components, and utilizing **Leaflet** for map functionalities.
* **Backend:** Developed using the **Spring Boot** framework, employing **Spring Security** for authentication and authorization.
* **Database:** Utilized **MySQL** for data persistence.
* **Testing Tools:** **Vitest** for frontend unit/component testing, **JUnit 5** for backend unit/integration testing, and **Postman** for API testing.
* **Collaboration & Version Control:** Employed **Git** for version control, hosted the project on **GitHub**, utilized **GitHub Issues** for task and defect tracking, and **GitHub Wiki** for documentation management.

## Development Process

The project followed a simplified **Scrum** agile development methodology, iteratively developed over four sprints (approximately two weeks each). The team held regular planning meetings, daily stand-ups (status syncs), and review/retrospective meetings, maintaining effective communication and process documentation via GitHub Issues and Wiki.

## Conclusion

This project successfully delivered a functionally complete and stable e-scooter rental system simulation application according to the defined goals and requirements. Through effective collaboration and iterative development across four sprints, the team overcame technical challenges and ultimately fulfilled all items specified in the project backlog, achieving the desired project outcomes.