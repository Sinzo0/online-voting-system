# Requirements Document

## Elicitation Techniques
Brainstorming, analysis of the paper-based election process, user stories, and prototype review.

## Functional Requirements
| ID | Requirement |
|---|---|
| FR1 | The system shall let the administrator log in with a username and password. |
| FR2 | The system shall block all administrator pages for users who are not logged in. |
| FR3 | The system shall let the administrator add, edit, delete and search students. |
| FR4 | The system shall reject a duplicate Student ID and an invalid email address. |
| FR5 | The system shall let the administrator add, edit and delete candidates, with an optional photo. |
| FR6 | The system shall let the administrator create an election with a title, description, start time and end time. |
| FR7 | The system shall let the administrator start and close an election, and shall allow only one active election. |
| FR8 | The system shall generate a unique QR code for each eligible student. |
| FR9 | The system shall store only the hash of each voting token, and the QR code shall hold no personal data. |
| FR10 | The system shall let the administrator download, print and replace QR codes. |
| FR11 | The system shall open the voting page when a valid QR code is scanned. |
| FR12 | The system shall reject invalid, used or expired QR codes with a clear message. |
| FR13 | The system shall allow voting only while the election is active and inside its time window. |
| FR14 | The system shall let a student select one candidate and confirm the vote. |
| FR15 | The system shall record each vote anonymously and mark the token as used in one transaction. |
| FR16 | The system shall display turnout statistics on the administrator dashboard. |
| FR17 | The system shall show candidate results only after the election is closed. |
| FR18 | The system shall display results as a table, a bar chart and a doughnut chart, and shall show a tie when it occurs. |

## Non-Functional Requirements
| ID | Category | Requirement |
|---|---|---|
| NFR1 | Security | Passwords shall be hashed, and every form shall use CSRF protection. |
| NFR2 | Security | All database queries shall be parameterised to prevent SQL injection. |
| NFR3 | Privacy | The votes table shall not store the voter's name, ID or token. |
| NFR4 | Reliability | Duplicate votes shall be prevented, even for simultaneous submissions. |
| NFR5 | Usability | The voting page shall work on a phone and need no account or app. |
| NFR6 | Performance | Pages shall load within 3 seconds on a local network. |
| NFR7 | Portability | The system shall run locally on Windows with Python 3.10 or newer. |
| NFR8 | Maintainability | The code shall be organised in separate files and be easy for a beginner to read. |
| NFR9 | Data integrity | The database shall enforce unique IDs and foreign keys. |

## Constraints and Assumptions
The system runs on a local network without HTTPS. Students own a phone with a camera. QR codes are handed out privately by the administrator. This is an academic prototype, not a certified election system.