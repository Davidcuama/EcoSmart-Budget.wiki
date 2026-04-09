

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
[https://youtu.be/Sr-VBnZm9rE]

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
# Deliverable 2 - Solution Design & Functionality Preview

**Project:** EcoSmart Budget - Personal Financial Management Platform
**Course:** ST0251 - Sprint 2 - 2026-1
**Repository:** https://github.com/Davidcuama/EcoSmart-Budget

---

### Team

| Name | GitHub | Role |
|---|---|---|
| David Cuadros | [@Davidcuama](https://github.com/Davidcuama) | Product Owner / Lead Developer |
| Victor Infante | [@Vinfante06](https://github.com/Vinfante06) | Developer - Sprint 2 Lead |
| Miguel Mercado | [@MiguelMercado](https://github.com/MiguelMercado) | Developer |

---

## 1. Architecture & Data

### 1.1 Deployment Diagram


<img width="618" height="801" alt="1_1_deployment" src="https://github.com/user-attachments/assets/77519b58-7ea2-4631-a89c-569619b4b84b" />



The deployment diagram below illustrates the physical distribution of EcoSmart Budget across hardware nodes and how they integrate. The system follows a three-tier client-server architecture deployed on a standard cloud infrastructure.

> [Insert Deployment Diagram here - draw.io / GenMyModel / UML]

#### Node Descriptions

| Node | Type | Technologies & Versions | Description |
|---|---|---|---|
| Client Device | User Device | Web Browser (Chrome 120+, Firefox 120+) | End-user's desktop or mobile device. Renders the HTML/CSS/JS frontend through a standard browser. |
| Web Server | Application Server | Flask 3.0 / Python 3.12, Gunicorn 21.x | Handles HTTP requests, serves the application, manages routing and business logic. Deployed on a Linux-based cloud instance. |
| Database Server | Database Node | SQLite 3.x (dev) / PostgreSQL 16 (prod) | Relational database storing all user data, financial records, budgets, and savings goals with referential integrity. |
| Static Assets | CDN | GitHub Pages / Cloudflare CDN | Distributes static files (CSS, JS, images) to reduce latency. |

---

### 1.2 Component Diagram

The component diagram shows the software modules of EcoSmart Budget and their dependency relationships. The architecture follows an MVC (Model-View-Controller) pattern with a clear separation between data, logic, and presentation layers.

> [Insert Component Diagram here - draw.io / GenMyModel / UML]

<img width="1186" height="944" alt="1_2_components" src="https://github.com/user-attachments/assets/229340de-ea9b-4040-aa19-1015ac80707c" />



#### Module Descriptions

| Module | Responsibility | Depends On |
|---|---|---|
| Auth Module | Handles user registration, login, session management, and password hashing using Flask-Login and Werkzeug. | User Model, Database Layer |
| Dashboard Module | Aggregates financial KPIs and renders the main summary screen with charts (Chart.js). | Budget, Expense, Income Modules |
| Income Module | Records, edits, and deletes income entries. Associates each entry with a user and date. | User Model, Database Layer |
| Expense Module | Records expense entries with category, amount, and date. Calculates real-time remaining budget. | Category, Budget Modules, Database Layer |
| Budget Module | Creates and tracks monthly budgets per category. | Category, Expense Modules, Database Layer |
| Savings Goal Module | Allows users to define savings goals and track progress over time (Sprint 2). | User Model, Database Layer |
| Category Module | Manages custom and default expense categories. Used as reference by Expense and Budget modules. | Database Layer |
| Analytics Module | Generates financial statistics, comparisons, and spending pattern analysis across time periods. | Expense, Income, Budget Modules |
| Database Layer (ORM) | Abstracts all database interactions using SQLAlchemy ORM. Provides CRUD operations and query interface. | SQLite / PostgreSQL |
| Frontend (Templates) | Jinja2 HTML templates with Bootstrap 5.3 for responsive layout and Chart.js 4.x for data visualization. | All backend modules via Flask routes |

---

### 1.3 Data Model

The following relational database schema (RDS) captures all entities required by EcoSmart Budget. Primary keys are underlined; foreign key relationships enforce referential integrity as per constraint DR4 from the SRS.

> [Insert Relational Database Model (RDS) here - draw.io / GenMyModel / ERD tool]


<img width="1412" height="1159" alt="1_3_erd" src="https://github.com/user-attachments/assets/9bff21de-dded-4569-ae88-3385736ad6b6" />



#### Entity Descriptions

| Entity | Attributes | Relationships |
|---|---|---|
| User | PK: user_id (INT), username (VARCHAR 50), email (VARCHAR 100) UNIQUE, password_hash (VARCHAR 256), created_at (DATETIME) | 1:N -> Income, Expense, Budget, SavingsGoal, Category |
| Income | PK: income_id (INT), FK: user_id, amount (DECIMAL 10,2), source (VARCHAR 100), date (DATE), notes (TEXT) | N:1 -> User |
| Expense | PK: expense_id (INT), FK: user_id, FK: category_id, amount (DECIMAL 10,2), description (VARCHAR 200), date (DATE), notes (TEXT) | N:1 -> User, N:1 -> Category |
| Category | PK: category_id (INT), FK: user_id (NULL = default), name (VARCHAR 80), color (VARCHAR 7), icon (VARCHAR 50) | 1:N -> Expense, 1:N -> Budget; N:1 -> User |
| Budget | PK: budget_id (INT), FK: user_id, FK: category_id, amount_limit (DECIMAL 10,2), month (DATE), alert_threshold (DECIMAL 5,2) | N:1 -> User, N:1 -> Category |
| SavingsGoal | PK: goal_id (INT), FK: user_id, name (VARCHAR 100), target_amount (DECIMAL 10,2), current_amount (DECIMAL 10,2), target_date (DATE), created_at (DATETIME) | N:1 -> User |

---

## 2. Mockups

The mockups below represent the views designed for Sprint 2 of EcoSmart Budget. Each mockup addresses three core UI questions:
- **What?** - Main content groups
- **Where?** - Structure of the information
- **How?** - Description and visualization of user-interface interaction

Sprint 2 functional requirements covered: FR11, FR15, FR16, FR18, FR20.

---

### 2.1 Financial Dashboard (FR11)

| What? | Where? | How? |
|---|---|---|
| Summary of monthly income, total expenses, remaining budget, and key financial indicators. | Top: Welcome header with current month. Center: KPI cards (income, expenses, balance). Bottom: Charts for category distribution and recent transactions. | Page loads with data aggregated from the current month. Charts render automatically. User can click a KPI card to navigate to the corresponding detail view. |

> [Insert mockup screenshot here]

---

### 2.2 Define Savings Goal (FR15)

| What? | Where? | How? |
|---|---|---|
| Form to create a new savings goal: goal name, target amount, current savings, and target date. | Top: Page header with back navigation. Center: Input form. Bottom: Save / Cancel buttons. | User fills in the form fields. Real-time validation on amount fields. Date picker for target date. Submit creates a new SavingsGoal record. |

> [Insert mockup screenshot here]

---

### 2.3 Savings Progress Tracking (FR16)

| What? | Where? | How? |
|---|---|---|
| List of savings goals with name, progress bar, current vs. target amount, and days remaining. | Top: Page title and Add Goal button. Center: Cards list, one card per goal with progress bar. | Click the add button to navigate to the Define Goal view. Click a card to edit or add funds. Progress bar updates dynamically as contributions are logged. |

> [Insert mockup screenshot here]

---

### 2.4 Transaction Filter and History (FR18)

| What? | Where? | How? |
|---|---|---|
| Transaction list with filters for date range, category, and amount range. Sortable table with pagination. | Transactions page. Filter bar at top. Results table below. Export button top-right. | User selects filter criteria and clicks Apply. Table refreshes with matching records. Clicking a row opens an edit modal. Pagination at bottom with options for 10, 25, or 50 rows per page. |

> [Insert mockup screenshot here]

---

### 2.5 Financial Statistics (FR20)

| What? | Where? | How? |
|---|---|---|
| Summary of key financial statistics: total income, total expenses, average spending per category, and monthly balance. | Dashboard > Statistics section. Cards at the top, detailed breakdown table below. | Data is calculated automatically from stored transactions. User can select the time period from a dropdown. Values update without page reload. |

> [Insert mockup screenshot here]

---

## 3. Repository

**https://github.com/Davidcuama/EcoSmart-Budget**

### 3.1 Repository Structure

| File / Folder | Purpose |
|---|---|
| `app.py` | Main Flask application entry point. Initializes app, registers blueprints, and starts the server. |
| `models.py` | SQLAlchemy ORM models: User, Income, Expense, Category, Budget, SavingsGoal. |
| `routes/` | Blueprint modules: auth.py, dashboard.py, expenses.py, income.py, budget.py, savings.py, analytics.py |
| `templates/` | Jinja2 HTML templates organized per module. Base template with Bootstrap 5.3 layout. |
| `static/` | CSS stylesheets, JavaScript files (Chart.js integration), and image assets. |
| `requirements.txt` | Python dependencies required to run the project. |
| `README.md` | Project overview, setup instructions, and commands to run locally. |

### 3.2 requirements.txt

```
Flask==3.0.0
Flask-SQLAlchemy==3.1.1
Flask-Login==0.6.3
Flask-WTF==1.2.1
Werkzeug==3.0.1
SQLAlchemy==2.0.25
WTForms==3.1.2
python-dotenv==1.0.0
Jinja2==3.1.3
email-validator==2.1.0.post1
```

### 3.3 README - Running Instructions

| Step | Command / Action |
|---|---|
| 1. Clone the repository | `git clone https://github.com/Davidcuama/EcoSmart-Budget.git` |
| 2. Navigate to project folder | `cd EcoSmart-Budget` |
| 3. Create a virtual environment | `python -m venv venv` |
| 4. Activate virtual environment | Windows: `venv\Scripts\activate` - Mac/Linux: `source venv/bin/activate` |
| 5. Install dependencies | `pip install -r requirements.txt` |
| 6. Initialize the database | `python -c "from app import db; db.create_all()"` |
| 7. Run the application | `flask run` or `python app.py` |
| 8. Open in browser | Navigate to `http://localhost:5000` |

---

## 4. Video

**Video link:** [ADD YOUTUBE / VIMEO LINK HERE]

All team members appear in the video. Length: 4:00 - 5:00 minutes.

### Video Structure

| Segment | Duration | Content | Presenter |
|---|---|---|---|
| Pitch | 00:01:00 | Team members, project name (EcoSmart Budget), problem, proposed solution, current progress and next milestones. | Victor Infante |
| Requirements Explanation | 00:02:00 | Walk-through of Sprint 2 requirements: FR11 (dashboard), FR15 (savings goals), FR16 (savings tracking), FR18 (transaction filtering), FR20 (financial statistics). | All members |
| Functional Demo | 00:02:00 | Live demo of working Sprint 2 features: financial dashboard, savings goal creation, savings progress tracking, transaction filter, and financial statistics. | All members |

---

## 5. Project Management

### 5.1 Sprint 2 Requirements Backlog

Full backlog tracked as GitHub Issues: https://github.com/Davidcuama/EcoSmart-Budget/issues

| ID | Requirement | Sprint | Status | Responsible |
|---|---|---|---|---|
| FR1 | Register new users securely | Sprint 1 | Done | David Cuadros |
| FR2 | Authenticate registered users | Sprint 1 | Done | David Cuadros |
| FR3 | Record income entries with amount and date | Sprint 1 | Done | Miguel Mercado |
| FR4 | Record expense entries with category and amount | Sprint 1 | Done | Miguel Mercado |
| FR5 | Create monthly budgets per category | Sprint 1 | Done | Victor Infante |
| FR6 | Retrieve and display transaction history | Sprint 2 | Done | Victor Infante |
| FR7 | Generate basic income/expense charts | Sprint 1 | Done | David Cuadros |
| FR8 | Manage custom expense categories | Sprint 1 | Done | Miguel Mercado |
| FR9 | Validate all financial inputs | Sprint 1 | Done | Team |
| FR10 | Calculate remaining budget in real time | Sprint 1 | Done | Victor Infante |
| FR11 | Display financial dashboard | Sprint 2 | In Progress | David Cuadros |
| FR15 | Define savings goals | Sprint 2 | In Progress | Victor Infante |
| FR16 | Track savings goal progress | Sprint 2 | In Progress | Victor Infante |
| FR18 | Filter transactions by date/category/amount | Sprint 2 | Done | David Cuadros |
| FR20 | Calculate key financial statistics | Sprint 2 | Done | Miguel Mercado |

---

### 5.2 Sprint 2 Retrospective

**Sprint Lead:** Victor Infante (@Vinfante06)

| Category | Item |
|---|---|
| Continue Doing | Daily async check-ins via WhatsApp keep everyone aligned between weekly meetings. |
| Continue Doing | Using GitHub Issues with Sprint labels has kept the backlog organized and visible. |
| Continue Doing | Code reviews on PRs before merging have caught several bugs before reaching main. |
| Start Doing | Write unit tests for route handlers and models - currently no test coverage exists. |
| Start Doing | Add commit message templates to enforce descriptive commits across the team. |
| Start Doing | Document API endpoints in the wiki to make frontend-backend integration clearer. |
| Stop Doing | Committing directly to main without a PR - all changes must go through a feature branch. |
| Stop Doing | Leaving unresolved merge conflicts in branches for days - resolve within 24 hours. |
| Stop Doing | Starting implementation without first updating the corresponding GitHub Issue. |

---

### 5.3 Class Activities

Class activities and assignments are documented in the [Activities](https://github.com/Davidcuama/EcoSmart-Budget/wiki/Activities) wiki page.
