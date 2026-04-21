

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
| Miguel Mercado | [@MiguelMercado00](https://github.com/MiguelMercado00) | Developer |

---

## 1. Architecture & Data

### 1.1 Deployment Diagram

<img width="1400" height="780" alt="1_deployment_diagram" src="https://github.com/user-attachments/assets/51a7cabd-20f4-4748-b58c-0e35fcbe0258" />



The deployment diagram illustrates the physical distribution of EcoSmart Budget across hardware nodes. The system follows a classic client-server web architecture and is designed to run on a Linux-based cloud instance.

#### Node Descriptions

| Node | Type | Technologies & Versions | Description |
|---|---|---|---|
| Client device (PC) | User device | Windows / MacOS, modern browser (Chrome, Firefox, Edge, Safari) | Entry point from desktop. Renders the Jinja / Django templates styled with Bootstrap 5.3 and interacts via HTTP. |
| Client device (Mobile) | User device | Android / iOS, mobile browser | Entry point from mobile. Same HTML/CSS/JS is served; layout is responsive thanks to Bootstrap's grid. |
| Cloud Server | Application server | Linux, Python 3.11, pip, git, Django 5.2, Pillow, matplotlib, Bootstrap, Chart.js, SQLite3 | Hosts the Django project `ecosmart_budget_project`. Runs the `budget` app (custom) and leverages `django.contrib.auth` for authentication. Stores all data in a local SQLite3 database. |
| CDN (optional) | Static assets | Cloudflare / GitHub Pages | Serves static files (CSS, JS, icons) with lower latency. Not mandatory for the development environment. |

The grey/purple package labeled *EcoSmart Django project* lists the two Django apps (`budget`, `accounts`), the `requirements.txt` dependency file, and the SQLite3 database with its six tables: `User`, `Categoria`, `Ingreso`, `Gasto`, `Presupuesto`, and `SavingsGoal`.

---

### 1.2 Component Diagram


<img width="1400" height="754" alt="2_component_diagram" src="https://github.com/user-attachments/assets/f3ebac89-9740-4e93-a773-b29fa06d697c" />


The component diagram represents the software modules of EcoSmart Budget and their dependency relationships. Because the project uses Django, there are exactly two components: the custom app `budget` and the built-in `accounts` (provided by `django.contrib.auth`). Every lollipop around a component is a *provided interface* — it corresponds to a URL route and a view function in the Django app.

#### Component `budget`

| Function | Responsibility |
|---|---|
| `home` | Main financial dashboard aggregating monthly income, expenses, balance and charts. |
| `statistics` | Detailed statistics view: totals, averages, charts by category and month (Chart.js). |
| `history` | Unified transaction list with sortable columns, filters for date/category/amount and pagination. |
| `income` | Record and list income entries (amount, source, date). |
| `expense` | Record and list expense entries (amount, category, description, date). |
| `budget` | Create and edit monthly budgets per category. |
| `remaining` | Show the real-time remaining amount for each budget. |
| `categories` | Manage user-owned expense categories (create / rename / delete). |
| `goal` *(Sprint 2)* | Define a new savings goal (target amount, target date). |
| `trackGoal` *(Sprint 2)* | Track progress of savings goals with a progress bar and days remaining. |

#### Component `accounts`

| Function | Responsibility |
|---|---|
| `signup` | Public endpoint to register a new user (stores hashed password via Django's default hasher). |
| `login` | Session-based login using Django's built-in `LoginView`. |
| `logout` | Ends the current session using Django's built-in `LogoutView`. |

#### Dependencies

Virtually every view in `budget` is decorated with `@login_required`, so the entire module depends on the `login` interface exposed by `accounts`. This is drawn as a collector dashed arrow at the bottom of the component diagram. The only function that does **not** require authentication is `signup`, which is itself part of `accounts`.

---

### 1.3 Functional Requirements Mapping

<img width="1400" height="775" alt="3_functional_requirements_diagram" src="https://github.com/user-attachments/assets/97aaa34f-986e-4760-a5f0-4a32ebdd66b3" />


The following table maps each functional requirement currently in the product backlog to the component and function that implements it.

| ID | Requirement | Component | Function |
|---|---|---|---|
| FR1 | The system must register new users securely | accounts | signup |
| FR2 | The system must authenticate registered users | accounts | login |
| FR3 | The system shall record income entries with amount and date | budget | income |
| FR4 | The system shall record expense entries with category, date, and amount | budget | expense |
| FR5 | The system must create monthly budgets per category | budget | budget |
| FR6 | The system shall retrieve and display transaction history | budget | history |
| FR7 | The system shall generate basic charts showing income and expense distribution | budget | statistics |
| FR8 | The system must manage custom expense categories | budget | categories |
| FR9 | The system must validate that all financial inputs are positive and complete | *(cross-cutting)* | applied in every create view via Django Forms |
| FR10 | The system shall calculate the remaining budget in real time after each expense | budget | remaining |
| FR11 | The system should display a financial dashboard summarizing monthly activity | budget | home |
| FR15 | The system should allow users to define savings goals | budget | goal |
| FR16 | The system shall track savings goal progress over time | budget | trackGoal |
| FR18 | The system shall filter transactions by date, category, or amount | budget | history *(filter bar)* |
| FR20 | The system will calculate key financial statistics such as totals and averages | budget | statistics |

*Requirements FR12–FR14, FR17, FR19 and FR21–FR28 are out of scope for the current sprint and are not represented in the diagrams.*

---

### 1.4 Data Model

<img width="1400" height="620" alt="4_data_model_diagram" src="https://github.com/user-attachments/assets/392ac492-a6c9-4641-a86d-80c43cfafb55" />



The data model uses the **entities actually defined in `budget/models.py`** (Spanish names kept to match the code) plus Django's built-in `User` model and the new `SavingsGoal` entity planned for Sprint 2. The dashed purple boxes indicate which Django app owns each entity.

#### Entity Descriptions

| Entity | App | Attributes | Relationships |
|---|---|---|---|
| User | accounts | PK: id, username, email, password, date_joined | 1:N → Categoria, Ingreso, Gasto, Presupuesto, SavingsGoal |
| Categoria | budget | PK: id, name, color, icon; FK: user | 1:N → Gasto, 1:N → Presupuesto; N:1 → User |
| Ingreso | budget | PK: id, amount, date, source, notes; FK: user | N:1 → User |
| Gasto | budget | PK: id, amount, date, description, notes; FK: categoria, FK: user | N:1 → User, N:1 → Categoria |
| Presupuesto | budget | PK: id, amount_limit, month, alert_threshold; FK: categoria, FK: user | N:1 → User, N:1 → Categoria |
| SavingsGoal *(Sprint 2)* | budget | PK: id, name, target_amount, current_amount, target_date, created_at; FK: user | N:1 → User |

The primary business relationship is between `Categoria` and `Gasto`/`Presupuesto` (drawn in solid green). Every financial entity additionally has an FK to `User` (drawn in dashed purple, routed through a spine for clarity) so that all data is scoped per user — fulfilling requirement **DR3** (maintain relationships between users and their financial records) from the SRS.

---

### 1.5 Implementation Diagram


<img width="1400" height="1050" alt="5_implementation_diagram" src="https://github.com/user-attachments/assets/106a7e27-4275-417a-984c-c1f32ca715ff" />


This diagram shows the mapping between the component model and the actual Django project structure on disk. The outer grey container is the Django *project* `ecosmart_budget_project`; inside it live the two Django *apps* `accounts` and `budget`, plus the `requirements.txt` file.

- The **`accounts` app** is a thin wrapper over `django.contrib.auth`. It only contributes two templates (`login.html`, `signup.html`) and a small URL configuration that binds Django's built-in `LoginView` / `LogoutView` and a custom `signup_view`.
- The **`budget` app** contains all the business logic. Its `templates/` folder holds one HTML file per route (`home.html`, `ingreso.html`, `gasto.html`, `presupuesto.html`, `restante.html`, `historial.html`, `estadisticas.html`, `categorias.html`, plus `goal.html` and `track_goal.html` for Sprint 2).
- **`views.py`** exposes one function per functional requirement. Every authenticated operation is decorated with `@login_required` to enforce the dependency on `accounts.login`. Input validation (FR9) is delegated to Django `ModelForm`s inside each create view.
- **`models.py`** declares the ORM classes `Categoria`, `Ingreso`, `Gasto`, `Presupuesto` and `SavingsGoal`, which Django translates into the SQLite3 tables shown in the deployment diagram.

---

## 2. Mockups

The mockups below represent the views designed for Sprint 2 of EcoSmart Budget. Each mockup addresses three core UI questions:
- **What?** — Main content groups
- **Where?** — Structure of the information on screen
- **How?** — Description of user interaction

Sprint 2 functional requirements covered: FR11, FR15, FR16, FR18, FR20.

### 2.1 Financial Dashboard (FR11)

| What? | Where? | How? |
|---|---|---|
| Summary of monthly income, total expenses, remaining budget, and key financial indicators. | Top: welcome header with current month. Center: KPI cards (income, expenses, balance). Bottom: charts for category distribution and recent transactions. | Page loads with data aggregated from the current month. Charts render automatically. Clicking a KPI card navigates to the corresponding detail view. |

> *[Insert mockup screenshot here]*

### 2.2 Define Savings Goal (FR15)

| What? | Where? | How? |
|---|---|---|
| Form to create a new savings goal: goal name, target amount, current savings, and target date. | Top: page header with back navigation. Center: input form. Bottom: Save / Cancel buttons. | User fills the form fields. Real-time validation on amount fields. Date picker for target date. Submit creates a new `SavingsGoal` record. |

> *[Insert mockup screenshot here]*

### 2.3 Savings Progress Tracking (FR16)

| What? | Where? | How? |
|---|---|---|
| List of savings goals with name, progress bar, current vs. target amount, and days remaining. | Top: page title and "Add Goal" button. Center: cards list, one per goal, with a progress bar. | Click the add button to navigate to the *Define Goal* view. Click a card to edit or add funds. Progress bar updates dynamically as contributions are logged. |

> *[Insert mockup screenshot here]*

### 2.4 Transaction Filter and History (FR18)

| What? | Where? | How? |
|---|---|---|
| Transaction list with filters for date range, category, and amount range. Sortable table with pagination. | Transactions page. Filter bar at top, results table below, export button top-right. | User selects filter criteria and clicks Apply. Table refreshes with matching records. Clicking a row opens an edit modal. Pagination at bottom with options for 10, 25, or 50 rows per page. |

> *[Insert mockup screenshot here]*

### 2.5 Financial Statistics (FR20)

| What? | Where? | How? |
|---|---|---|
| Summary of key financial statistics: total income, total expenses, average spending per category, and monthly balance. | Dashboard > Statistics section. Cards at the top, detailed breakdown table below. | Data is calculated automatically from stored transactions. User can select the time period from a dropdown. Values update without full page reload. |

> *[Insert mockup screenshot here]*

---

## 3. Repository

**https://github.com/Davidcuama/EcoSmart-Budget**

### 3.1 Repository Structure

The project follows the standard Django layout: one project container (`EcoSmart/`) and one custom app (`budget/`). Authentication is delegated to `django.contrib.auth`, so no separate `accounts` directory is required on disk.

| File / Folder | Purpose |
|---|---|
| `manage.py` | Django command-line utility (runserver, migrate, makemigrations, createsuperuser, …). |
| `EcoSmart/settings.py` | Global configuration: installed apps, database, middleware, `LOGIN_URL`, `LOGIN_REDIRECT_URL`, static files, etc. |
| `EcoSmart/urls.py` | Root URL configuration. Includes `budget.urls` and the auth URLs (`accounts/`). |
| `budget/models.py` | ORM models: `Categoria`, `Ingreso`, `Gasto`, `Presupuesto` (+ `SavingsGoal` from Sprint 2). |
| `budget/views.py` | View functions implementing every FR (`home`, `income`, `expense`, `budget`, `remaining`, `categories`, `history`, `statistics`, `goal`, `track_goal`). |
| `budget/forms.py` | `ModelForm` classes that enforce FR9 (input validation). |
| `budget/urls.py` | App-level routes bound to each view. |
| `templates/budget/` | HTML templates (one per view) extending a base template with Bootstrap 5.3. |
| `static/` | CSS, JS (Chart.js integration), icons. |
| `db.sqlite3` | SQLite3 database file (dev only — excluded from VCS in production). |
| `requirements.txt` | Python dependencies. |
| `README.md` | Overview, setup instructions, available routes. |

### 3.2 requirements.txt

```
Django==5.2
Pillow
matplotlib
```

> Note: Bootstrap 5.3 and Chart.js are loaded as CDN assets from the base template, not through `pip`, so they do not appear in `requirements.txt`.

### 3.3 README — Running Instructions

| Step | Command / Action |
|---|---|
| 1. Clone the repository | `git clone https://github.com/Davidcuama/EcoSmart-Budget.git` |
| 2. Navigate to the Django project folder | `cd EcoSmart-Budget/EcoSmart` |
| 3. *(Recommended)* Create a virtual environment | `python -m venv venv` |
| 4. Activate the virtual environment | Windows: `venv\Scripts\activate` — macOS/Linux: `source venv/bin/activate` |
| 5. Install dependencies | `pip install -r requirements.txt` |
| 6. Apply database migrations | `python manage.py migrate` |
| 7. *(Optional)* Create a superuser | `python manage.py createsuperuser` |
| 8. Run the development server | `python manage.py runserver` |
| 9. Open in browser | Navigate to `http://127.0.0.1:8000/` |

---

## 4. Video

**Video link:** *[ADD YOUTUBE / VIMEO LINK HERE]*

All team members appear in the video. Length: 4:00 – 5:00 minutes.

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

### 5.2 Sprint 2 Retrospective

**Sprint Lead:** Victor Infante (@Vinfante06)

| Category | Item |
|---|---|
| Continue Doing | Daily async check-ins via WhatsApp keep everyone aligned between weekly meetings. |
| Continue Doing | Using GitHub Issues with Sprint labels has kept the backlog organized and visible. |
| Continue Doing | Code reviews on PRs before merging have caught several bugs before reaching `main`. |
| Start Doing | Write unit tests for view functions and models — currently no test coverage exists. |
| Start Doing | Add commit-message templates to enforce descriptive commits across the team. |
| Start Doing | Document URL routes in the wiki to make frontend-backend integration clearer. |
| Stop Doing | Committing directly to `main` without a PR — all changes must go through a feature branch. |
| Stop Doing | Leaving unresolved merge conflicts in branches for days — resolve within 24 hours. |
| Stop Doing | Starting implementation without first updating the corresponding GitHub Issue. |

### 5.3 Class Activities

Class activities and assignments are documented in the [Activities](https://github.com/Davidcuama/EcoSmart-Budget/wiki/Activities) wiki page.