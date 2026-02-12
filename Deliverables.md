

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

## 2.1 Functional Requirements

| ID | Requirement |
|----|------------|
| FR1 | The system must register new users securely. |
| FR2 | The system must authenticate registered users. |
| FR3 | The system shall record income entries with amount and date. |
| FR4 | The system shall record expense entries with category, date, and amount. |
| FR5 | The system must create monthly budgets per category. |
| FR6 | The system shall retrieve and display transaction history. |
| FR7 | The system shall generate basic charts showing income and expense distribution. |
| FR8 | The system must manage custom expense categories. |
| FR9 | The system must validate that all financial inputs are positive and complete. |
| FR10 | The system shall calculate the remaining budget in real time after each expense. |
| FR11 | The system should display a financial dashboard summarizing monthly activity. |
| FR12 | The system should trigger alerts when a budget threshold is reached. |
| FR13 | The system should recommend a percentage-based budget distribution. |
| FR14 | The system shall compare planned budget versus actual spending. |
| FR15 | The system should allow users to define savings goals. |
| FR16 | The system shall track savings goal progress over time. |
| FR17 | The system should analyze spending patterns across periods. |
| FR18 | The system shall filter transactions by date, category, or amount. |
| FR19 | The system should allow configuration of custom alert thresholds. |
| FR20 | The system will calculate key financial statistics such as totals and averages. |
| FR21 | The system can support multi-month budget tracking. |
| FR22 | The system can generate advanced monthly analytics views. |
| FR23 | The system could generate automated monthly financial reports. |
| FR24 | The system can export reports in PDF format. |
| FR25 | The system can export reports in Excel format. |
| FR26 | The system could detect anomalous or unusual expenses. |
| FR27 | The system could generate AI-based personalized financial recommendations. |
| FR28 | The system can notify users about detected anomalies. |

---

### 2.2 Usability Requirements

| ID | Requirement |
|----|------------|
| UR1 | The system shall allow new users to complete onboarding in less than 5 minutes. |
| UR2 | The system shall provide real-time validation feedback on forms. |
| UR3 | The system shall be responsive across desktop and mobile devices. |
| UR4 | The system shall display clear and informative error messages. |
| UR5 | The system shall follow accessible design principles (WCAG 2.1 AA). |

---

### 2.3 Logical Database Requirements

| ID | Requirement |
|----|------------|
| DR1 | The system shall store user account information securely. |
| DR2 | The system shall store income, expense, category, and budget data. |
| DR3 | The system shall maintain relationships between users and their financial records. |
| DR4 | The system shall enforce referential integrity between entities. |
| DR5 | The system shall retain financial data for long-term historical analysis. |

---

### 2.4 Constraints

| ID | Constraint |
|----|------------|
| CR1 | The system shall be implemented as a web application. |
| CR2 | The system shall use HTTPS for all communications. |
| CR3 | The system shall comply with applicable data privacy regulations. |
| CR4 | The system shall not integrate with external banking APIs. |

---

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
