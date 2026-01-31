# Deliverables

---

## [Deliverable 1 – Project Definition and SRS](Deliverable-1---Project-Definition-and-SRS)

## [Deliverable 2 – Solution Design + Functionality Preview](Deliverable-2---Solution-Design--Functionality-Preview)

## [Deliverable 3 – MVP](Deliverable-3---MVP)



# Deliverable 1 – Project Definition and Software Requirements Specification (SRS)

---

## 1. Introduction

### 1.1 Product Perspective

The Personal Financial Management Platform is a web-based application designed to help individuals manage their income, expenses, budgets, and savings.  
The system operates as a standalone web application and does not depend on external financial institutions or banking systems.

The platform interacts with:
- Users through a web-based user interface.
- A backend server responsible for business logic.
- A relational database that stores financial and user data.

---

### 1.2 Product Functions

The system provides the following main functions:
- User authentication and account management.
- Registration and management of income sources.
- Expense tracking by categories.
- Monthly budget creation and monitoring.
- Visualization of financial information through charts.
- Savings goal definition and tracking.
- Financial analysis and recommendations.

---

### 1.3 User Characteristics

The intended users are:
- University students with basic digital skills.
- Young adults and professionals with regular income.
- Users with no advanced financial knowledge.

Users are expected to have:
- Basic experience using web applications.
- Access to a desktop or mobile device with internet connectivity.
- No specific accessibility limitations required for the initial version.

---

### 1.4 Limitations

The system is subject to the following limitations:
- No automatic integration with banking institutions.
- Manual input of financial data by users.
- Web-only deployment (no native mobile application).
- Compliance with standard web security and privacy regulations.
- The system does not provide investment or cryptocurrency management.

---

## 2. Specific Requirements

### 2.1 Functional Requirements

| ID | Requirement |
|----|------------|
| FR01 | The system shall allow users to register, log in, and log out securely. |
| FR02 | The system shall allow users to register one or more income sources. |
| FR03 | The system shall allow users to register expenses with category, date, and amount. |
| FR04 | The system shall allow users to create monthly budgets per category. |
| FR05 | The system shall display a complete transaction history. |
| FR06 | The system shall display charts showing expense distribution by category. |
| FR07 | The system shall allow users to create and manage custom categories. |
| FR08 | The system shall validate that all financial amounts are positive numbers. |
| FR09 | The system shall update the remaining budget in real time after each expense. |
| FR10 | The system shall display a monthly financial dashboard. |
| FR11 | The system shall notify users when a budget limit is close to being exceeded. |
| FR12 | The system shall suggest a recommended budget distribution. |
| FR13 | The system shall allow users to define savings goals. |
| FR14 | The system shall analyze spending habits over time. |
| FR15 | The system shall compare budgeted versus actual spending. |
| FR16 | The system shall allow advanced filtering of transactions. |
| FR17 | The system shall display key financial statistics. |
| FR18 | The system shall allow multi-month budget tracking. |
| FR19 | The system could provide AI-based financial recommendations. |
| FR20 | The system could generate automated monthly financial reports. |

---

### 2.2 Usability Requirements

| ID | Requirement |
|----|------------|
| UR01 | The system shall allow new users to complete onboarding in less than 5 minutes. |
| UR02 | The system shall provide real-time validation feedback on forms. |
| UR03 | The system shall be responsive across desktop and mobile devices. |
| UR04 | The system shall display clear error messages for invalid inputs. |
| UR05 | The system shall follow accessible design principles (WCAG 2.1 AA). |

---

### 2.3 Logical Database Requirements

| ID | Requirement |
|----|------------|
| DR01 | The system shall store user account information securely. |
| DR02 | The system shall store income, expense, and budget data. |
| DR03 | The system shall maintain relationships between users and financial records. |
| DR04 | The system shall ensure referential integrity between entities. |
| DR05 | The system shall retain financial data for long-term historical analysis. |

---

### 2.4 Constraints

| ID | Constraint |
|----|------------|
| CR01 | The system shall be implemented as a web application. |
| CR02 | The system shall use HTTPS for all communications. |
| CR03 | The system shall comply with data privacy regulations. |
| CR04 | The system shall not integrate with external banking APIs. |

---

## 3. Video

**Video link:**  
[Add YouTube or Vimeo link here]

**Video content includes:**
- Project name
- Problem and opportunity
- Team members
- Proposed solution
- Top 12 functional requirements

---

## 4. Project Management

- GitHub repository created and maintained.
- Top 10 requirements recorded as issues.
- Weekly meetings documented in the Wiki.
- Retrospectives recorded after each sprint.
- Class assignments documented in the Wiki.

---
