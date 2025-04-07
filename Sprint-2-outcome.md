# Sprint 2 Outcome Summary

**Sprint Duration:** [Specify Sprint 2 Start Date] - [Specify Sprint 2 End Date]

## Sprint Goal Recap

The primary goal established during Sprint 2 planning was to implement core user functionalities (focusing on booking and account management basics) and foundational management interfaces, thereby creating a usable system prototype and improving the front-end/back-end integration based on the architecture established in Sprint 1. Basic testing practices were also planned to be introduced.

## Summary of Achievements

Sprint 2 resulted in the successful delivery of several key functionalities aligned with the sprint goal. Significant progress was made on user authentication, basic account viewing, scooter Browse (web), initial booking steps (web), and foundational management modules for users, scooters, and issue reporting/handling (web). The implementation advanced the integration between the application's front-end components (App and Web) and the back-end APIs.

While core planned objectives were largely met, certain planned elements, such as the map-based scooter view and the completion of the end-to-end booking/payment cycle, were deferred to Sprint 3.

## Delivered Functionality (Completed PBIs)

The following tables detail the Product Backlog Items (PBIs) successfully completed and demonstrated during Sprint 2.

### Customer Features Delivered

| Product Backlog Item (PBI)                     | Status                  | Description / Notes                                                                 |
| :--------------------------------------------- | :---------------------- | :---------------------------------------------------------------------------------- |
| User Registration                              | ✅ Completed            | Enables new users to create an account via the App interface.                       |
| User Login                                     | ✅ Completed            | Allows registered users to authenticate and access the App.                         |
| View Account Details                           | ✅ Completed            | Users can view their stored personal information (ID, contact, etc.) within the App. |
| Manage Payment Methods                         | 🟡 Partially Completed  | UI for managing payment methods exists in App; Web displays receipts. Full payment processing workflow pending completion. |
| Browse Available Scooters                      | ✅ Completed            | Provides users with a list of available scooters including key details (ID, status, battery, location) via the Web interface. |
| Book a Scooter                                 | ✅ Completed            | Users can initiate the scooter booking process through the Web interface.           |
| Select a Specific Scooter for Booking          | ✅ Completed            | Users can select a desired scooter from the available list on the Web.              |
| View Current/Past Booking Details & Receipts | ✅ Completed            | Displays basic current booking info in App; provides detailed history and receipts via Web. |
| Report an Issue/Fault with Scooter/Service   | ✅ Completed            | Allows users to submit detailed issue reports (type, urgency) via the Web interface.   |

### Manager Features Delivered

| Product Backlog Item (PBI)                      | Status                  | Description / Notes                                                                       |
| :---------------------------------------------- | :---------------------- | :---------------------------------------------------------------------------------------- |
| View System Overview Dashboard                  | ✅ Completed            | Provides managers with key operational metrics (totals: scooters, users, bookings, revenue) via the Web interface. |
| View and Manage Customer Accounts               | ✅ Completed            | Enables managers to access registered customer data and perform actions like account suspension via the Web interface. |
| Manage Scooter Fleet (Add/Edit/Delete/Maintain) | ✅ Completed            | Provides full CRUD capabilities and maintenance status management for the scooter fleet via the Web interface. |
| View and Manage All Bookings                    | ✅ Completed            | Allows managers to view all system bookings and perform administrative actions like cancellations via the Web interface. |
| View All User-Reported Issues                   | ✅ Completed            | Enables managers to access and review a list of all issues submitted by users via the Web interface. |
| Process and Resolve User-Reported Issues        | ✅ Completed            | Provides foundational capabilities for managers to handle reported issues via the Web interface. Specific resolution workflows may require further definition. |