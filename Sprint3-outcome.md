# Sprint 3 Outcome Summary

**Sprint Duration:** [4 8] - [4 22]

## Sprint Goal Recap

The primary goal defined for Sprint 3 was **to deliver a feature-complete Minimum Viable Product (MVP).** This involved encompassing the core user journey from registration through booking completion, implementing essential management functions, incorporating basic user feedback mechanisms and system configuration capabilities, and ensuring overall system stability for the final demonstration.

## Summary of Achievements

Sprint 3 marked substantial progress in realizing the MVP vision, successfully addressing several key objectives planned for the sprint.

**Core User Journey Completion:** The end-to-end user workflow for booking and completing a ride is now largely functional. Users can successfully log in (ID 1), view hire options and costs (ID 4), browse available scooters (ID 17), book a specific scooter for a chosen period (ID 5), receive email confirmation (ID 7), view stored booking details (ID 8), extend an ongoing booking (ID 11), end their ride (Implicit Requirement Complete), handle simulated card payment (ID 6), and view detailed receipts (Implicit Requirement Complete). The implementation of cancelling a booking (ID 12) was also completed.

**Key Feature Implementation:** Significant features planned for Sprint 3 were delivered:
* **Map Visualization (ID 18):** A visual map displaying scooter locations with markers providing basic information is now functional on both user and admin interfaces.
* **Admin Configuration (ID 16):** Administrators can now configure essential scooter details (like status, battery, location, maintenance dates) and manage per-minute pricing for different scooter models.
* **Reporting & Statistics (ID 19, ID 21):** Managers can view key income statistics, such as weekly income broken down by rental duration option (ID 19), and this weekly income data can be plotted graphically (ID 21). Basic daily income tracking (part of ID 20) is also visible.

**Non-Functional Aspects:** Progress was made on non-functional requirements, including providing a responsive UI structure (ID 24) and addressing basic accessibility concerns like color/font choices and implementing a light/dark mode toggle (ID 25). The system also handles scooter status updates upon booking (ID 10).

**Areas Falling Short of Plan:** While core functionality advanced significantly, some objectives set for Sprint 3 were not fully met.
* **Issue Management Loop:** The planned feedback loop involving user submission (ID 13 - Not Completed), manager prioritization (ID 14 - Not Completed), viewing prioritized issues (ID 15 - Not Completed), and providing feedback to users remains incomplete. Only the user submission part (from Sprint 2) and basic admin viewing/note-taking seem partially implemented based on prior analysis.
* **User Convenience Features:** Storing card details (ID 2 - Not Completed) and applying user discounts (ID 22 - Not Completed) were not implemented.
* **Other Features:** Staff booking for unregistered users (ID 9), detailed daily income tracking and analysis (ID 20), and demonstrating concurrent user support (ID 23) remain outstanding.

Overall, Sprint 3 delivered a functional core product demonstrating the primary user and admin flows, along with key configuration and visualization features, setting the stage for final refinements or addressing remaining scope in Sprint 4.

## Final Backlog Status (End of Sprint 3)

The following checklist details the final completion status of all Product Backlog Items at the conclusion of Sprint 3:

| ID | Description                                                                                                | Type | Priority | Status         |
| :--- | :--------------------------------------------------------------------------------------------------------- | :--- | :------- | :------------- |
| 1    | Support user accounts and user login                                                                       | F    | 1        | ✅ Completed   |
| 2    | Option to store customer's card details for quicker bookings                                               | F    | 2        | ❌ Not Completed |
| 3    | If ID 2: good security for user accounts                                                                   | NF   | 2        | ✅ Completed   |
| 4    | View hire options and cost: 1hr, 4hrs, 1day, 1week                                                         | F    | 1        | ✅ Completed   |
| 5    | Book an e-scooter; select e-scooter ID and hire period.                                                      | F    | 1        | ✅ Completed   |
| 6    | Handle card payment for booking (simulated)                                                                | F    | 1        | ✅ Completed   |
| 7    | Send booking confirmation via email                                                                        | F    | 2        | ✅ Completed   |
| 8    | Store booking confirmation and display on demand                                                           | F    | 1        | ✅ Completed   |
| 9    | (Staff) Take bookings for unregistered users (req ID 7)                                                    | F    | 2        | ❌ Not Completed |
| 10   | ID5: Update e-scooter status from available to unavailable                                                 | F    | 2        | ✅ Completed   |
| 11   | ID5: Option to extend current booking                                                                      | F    | 2        | ✅ Completed   |
| 12   | Cancel booking                                                                                             | F    | 1        | ✅ Completed   |
| 13   | Send short feedback for issues/faults                                                                      | F    | 2        | ❌ Not Completed |
| 14   | if ID13: Prioritise feedback - escalate to high priority, resolve for low priority                         | F    | 3        | ❌ Not Completed |
| 15   | if ID14: View high priority issues                                                                         | F    | 3        | ❌ Not Completed |
| 16   | Configure e-scooter details and costs.                                                                     | F    | 1        | ✅ Completed   |
| 17   | Display scooter list availability: availability/location if available                                        | F    | 2        | ✅ Completed   |
| 18   | Display the five scooter locations on a visual map                                                         | F    | 2        | ✅ Completed   |
| 19   | View weekly income for rental options: 1hr, 4hr, day, week (tracking popular hire length)                  | F    | 1        | ✅ Completed   |
| 20   | View combined daily income over a week duration (tracking popular hire days- include impact of other factors) | F    | 2        | ❌ Not Completed |
| 21   | If ID 19, 20: plot weekly income graphically                                                               | F    | 2        | ✅ Completed   |
| 22   | Discount applied for frequent users (8+hrs per week), students, senior citizens                            | F    | 2        | ❌ Not Completed |
| 23   | Support usage by multiple clients simultaneously                                                           | F    | 2        | ❌ Not Completed |
| 24   | Provide a responsive user interface                                                                        | NF   | 2        | ✅ Completed   |
| 25   | Address issues of accessibility (colour & font choices, etc)                                               | NF   | 2        | ✅ Completed   |

*(Type: F=Functional, NF=Non-Functional; Priority: 1=High, 2=Low, 3=Lower/Conditional)*