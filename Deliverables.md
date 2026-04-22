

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



# Deliverable 3 — MVP / Sprint 3

**Course:** Proyecto Integrador-1 (2026-1)
**Project:** EcoSmart Budget
**Repository:** https://github.com/Davidcuama/EcoSmart-Budget
**Team:**
- David Cuadros — `@Davidcuama` (Product Owner / Sprint 3 Lead)
- Victor Infante — `@Vinfante06`
- Miguel Mercado — `@MiguelMercado00`


## 1. Architecture & Data

> The architecture diagrams from Deliverable 2 were updated to reflect the seven new functional requirements delivered in Sprint 3: budget alerts (FR12), budget distribution recommendations (FR13), budget vs. actual comparison (FR14), spending-habits analysis (FR17), PDF export (FR24), Excel export (FR25), and AI-powered recommendations (FR27). Each subsection below lists the changes explicitly.

### 1.1. Deployment Diagram

<img width="1500" height="830" alt="1_deployment_diagram_v3" src="https://github.com/user-attachments/assets/072df0a7-29e7-4af2-a478-3c37d82da750" />


The deployment diagram shows how EcoSmart Budget is distributed across three tiers: the client devices (PC and mobile browsers), the cloud server running Linux with Python 3.11 and Django 5.2 on top of an SQLite3 database, and — new this sprint — an external call-out to OpenAI's HTTPS endpoint for AI recommendations. The Cloudflare CDN continues to serve static assets.

**Changes since Deliverable 2**

- **New external node:** `OpenAI API` (`api.openai.com/v1/chat/completions`, model `gpt-4o-mini`) is now reachable from the server over HTTPS. It powers FR27 (AI recommendations).
- **New libraries installed from the project** in the Linux execution environment: `openai`, `openpyxl`, `reportlab`, and `python-dotenv`. These implement FR27 (OpenAI client), FR25 (Excel writer), FR24 (PDF writer), and secure loading of environment variables.
- **New file artifact:** a `.env` file under the project root now stores `OPENAI_API_KEY` and `DJANGO_SECRET_KEY`. It is git-ignored.
- **New sub-package:** `budget/services/` groups the `ai.py`, `exporters.py`, and `alerts.py` modules that encapsulate the cross-cutting logic for these features.
- **Two new tables** in SQLite3: `Alert` and `Recommendation`. Reports (PDF / XLSX) are generated on demand and streamed to the browser — they are **not** persisted.

### 1.2. Component Diagram

<img width="1500" height="857" alt="2_component_diagram_v3" src="https://github.com/user-attachments/assets/5b658e50-04ff-4a12-84d7-5ad8b7479074" />


The system is still split into two first-class application components (`budget` and `accounts`), with `budget` owning all financial domain logic and `accounts` wrapping Django's built-in authentication. This sprint adds seven new provided interfaces on `budget` and introduces a new external component, `OpenAI API`, that `budget` depends on.

**Changes since Deliverable 2**

| Interface | Sprint | Requirement | Location |
|---|---|---|---|
| `compare` | **S3** | FR14 | top of `budget` |
| `habits` | **S3** | FR17 | top of `budget` |
| `alerts` | **S3** | FR12 | top of `budget` |
| `recommendBudget` | **S3** | FR13 | bottom of `budget` |
| `aiRec` | **S3** | FR27 | bottom of `budget` |
| `exportPDF` | **S3** | FR24 | bottom of `budget` |
| `exportExcel` | **S3** | FR25 | bottom of `budget` |

- **New external component** `OpenAI API` with a required interface `chat/completions`. The `aiRec` and `recommendBudget` functions on `budget` call it (green dashed arrow in the diagram).
- The `accounts` component's **public API is unchanged**; FR1 and FR2 were hardened inside it (password hashing, CSRF tokens on every form, email uniqueness check, friendlier form errors) but these changes do not modify the signup/login interfaces, only their implementation.
- Every new `budget` interface still depends on `accounts.login` — authentication is enforced at the view level via Django's `@login_required` decorator.

### 1.3. Data Model

<img width="1500" height="836" alt="4_data_model_diagram_v3" src="https://github.com/user-attachments/assets/d6b6aff8-9d94-4a1a-8845-f362d33db442" />


The relational model keeps its top row of domain entities (`Categoria`, `Gasto`, `Ingreso`, `SavingsGoal`) plus `Presupuesto`, all owned by a Django `User` through a `FK user` column. Sprint 3 adds two entities in a second row.

**Changes since Deliverable 2**

- **`Alert`** (new) — stores notifications emitted when a user's monthly spending in a category crosses the `alert_threshold` of its `Presupuesto`. Columns: `id`, `message`, `triggered_at`, `percentage`, `dismissed`, `FK presupuesto`, `FK user`. Supports FR12.
- **`Recommendation`** (new) — caches suggestions so we don't call OpenAI on every page load. Columns: `id`, `type` (`budget` / `ai` / `habit`), `content`, `source` (`rule` / `openai`), `generated_at`, `dismissed`, `FK user`. Supports FR13, FR17, FR27.
- **New relationships** — `Presupuesto 1 : N Alert` (solid green) and `User 1 : N Alert`, `User 1 : N Recommendation` (dashed purple, routed along the ownership spine).
- **PDF and Excel reports (FR24, FR25)** are generated on demand by the `exporters` service and streamed to the browser, so they introduce **no new entities**.

### 1.4. Implementation (reference)

<img width="1600" height="1227" alt="5_implementation_diagram_v3" src="https://github.com/user-attachments/assets/2af67916-0cee-47ea-91d4-e72e2b8c0251" />


The Django project structure was extended with five new templates (`alerts.html`, `comparison.html`, `habits.html`, `recommend.html`, `exports.html`), five new views (`alerts`, `compare_budget`, `spending_habits`, `recommend_budget`, `ai_recommend`, plus two export endpoints), a new `services/` sub-package (`ai.py`, `exporters.py`, `alerts.py`), and two new model classes (`Alert`, `Recommendation`). The `accounts` app was hardened in place — no new files, but the authentication paths now use CSRF tokens on every form, proper `set_password` hashing, and `EmailField(unique=True)`.

### 1.5. Functional Requirements Mapping (reference)

<img width="1500" height="879" alt="3_functional_requirements_diagram_v3" src="https://github.com/user-attachments/assets/93f5db37-446b-45a9-b706-1a31c3c3a2f6" />


Red badges mark requirements delivered in Sprint 1 or 2; blue badges mark requirements delivered in **Sprint 3** (FR12, FR13, FR14, FR17, FR24, FR25, FR27). FR1 and FR2 stay red because the original stubs were created in Sprint 1, but they were hardened during Sprint 3.

---

## 2. Corporate Image

### 2.1. Logo

<img width="1254" height="1254" alt="ecosmart_logo" src="https://github.com/user-attachments/assets/a5b9ad91-b5c6-4d7d-b908-203f67f28ef7" />


The logo combines three visual signals into one mark: a **bar chart** that grows from left to right (financial progress), a **leaf** (ecological / sustainable angle), all enclosed in a green **circle** that ties the mark together. The wordmark *EcoSmart-Budget* uses a dark-green → bright-green split that reinforces the brand's two promises — serious with your money, green with the planet.

### 2.2. Slogan

> **YOUR MONEY. YOUR FUTURE. OUR PLANET.**

The slogan is displayed in all caps under the logo inside the primary green bar, matching the horizontal underline used in the mark. It captures the three value pillars of the product in three short statements: the *personal* dimension (your money), the *temporal* dimension (your future), and the *collective / ecological* dimension (our planet).

### 2.3. Color palette

<img width="900" height="1183" alt="ecosmart_palette" src="https://github.com/user-attachments/assets/8a7e960e-4029-4701-8db4-a43731f2c2cb" />


The palette is built on Bootstrap's contextual colors, extended with a set of structure and neutral tones. **20 colors organised across 4 categories.**

**Primary semantic colors** — one hex per financial concept, used consistently across charts, buttons, and status indicators:

| Hex | Role | Used for |
|---|---|---|
| `#0c5aa0` | Azul principal | Primary brand color, headers, links |
| `#084a7a` | Azul oscuro navbar | Sticky navigation bar |
| `#dc3545` | Rojo / gastos | Every expense indicator (amounts, icons, bars) |
| `#198754` | Verde / ingresos | Every income indicator |
| `#0dcaf0` | Cyan / info | Informational tooltips and banners |
| `#ffc107` | Amarillo / alertas | Budget alerts (FR12), warnings |
| `#6f42c1` | Púrpura / ahorros | Savings goals (SavingsGoal) |
| `#0d6efd` | Azul / balance | Net balance and neutral totals |

**Backgrounds and structure / text**

| Hex | Role |
|---|---|
| `#f8f9fa` | Fondo body — main page background |
| `#ffffff` | Fondo cards — card and modal surfaces |
| `#f0f0f0` | Bordes sutiles — subtle dividers and card borders |
| `#2c3e50` | Texto oscuro — primary text |
| `#6c757d` | Gris medio — secondary text |
| `#8a92a2` | Subtítulos tenues — subtle subheadings |
| `#adb5bd` | Labels / secundario — form labels and helper text |

**Quick-action button colors** — one tone per primary action, shown at base (darker on hover):

| Hex | Action |
|---|---|
| `#198754` | Registrar ingreso |
| `#dc3545` | Registrar gasto |
| `#0d6efd` | Crear / editar presupuesto |
| `#6f42c1` | Crear meta de ahorro |
| `#fd7e14` | Secondary action (naranja) |
| `#20c997` | Positive highlight (teal) |
| `#e83e8c` | Special / premium (rosa) |
| `#17a2b8` | Cyan oscuro — secondary info |

### 2.4. Screenshots with brand integrated

> 📸 Replace each placeholder below with a real screenshot once the view is finalised. Each screenshot must show the logo in the top-left navbar (`#084a7a` background) and the corresponding palette colors applied.

1. **Home / dashboard** — showing the navbar with the logo, KPI cards using the primary blue, income in `#198754`, expenses in `#dc3545`.
   `[screenshot — home.html]`

2. **Expense registration** — form styled with the palette, "Registrar gasto" button in `#dc3545`.
   `[screenshot — gasto.html]`

3. **Budget alerts (FR12)** — alert cards using `#ffc107` as the accent, logo visible in navbar.
   `[screenshot — alerts.html]`

4. **AI recommendations (FR27)** — recommendation panel rendering a real OpenAI response, brand colors throughout.
   `[screenshot — recommend.html]`

---

## 3. Repository

**URL:** https://github.com/Davidcuama/EcoSmart-Budget

The repository has commits from all three team members throughout Sprint 3, each with descriptive messages (examples: `feat(FR12): emit budget alerts when spending crosses threshold`, `feat(FR27): integrate OpenAI client for personalised tips`, `feat(FR24): PDF export via reportlab`).

### 3.1. `requirements.txt` (Sprint 3)

```
Django>=5.2,<5.3
Pillow>=10.0
matplotlib>=3.8
openai>=1.12          # FR27 — AI recommendations
openpyxl>=3.1         # FR25 — Excel export
reportlab>=4.0        # FR24 — PDF export
python-dotenv>=1.0    # load OPENAI_API_KEY and DJANGO_SECRET_KEY from .env
```

### 3.2. `README.md` — running the project

```bash
# 1. Clone and enter the project
git clone https://github.com/Davidcuama/EcoSmart-Budget.git
cd EcoSmart-Budget

# 2. Create and activate a virtual environment
python -m venv .venv
source .venv/bin/activate          # Linux / macOS
.venv\Scripts\activate             # Windows

# 3. Install dependencies
pip install -r requirements.txt

# 4. Configure environment variables — copy .env.example and fill in your keys
cp .env.example .env
# then edit .env and set:
#   OPENAI_API_KEY=sk-...          # required for FR27
#   DJANGO_SECRET_KEY=...          # any long random string

# 5. Apply migrations (creates SQLite DB including the new Alert and Recommendation tables)
python manage.py migrate

# 6. (Optional) create a superuser for /admin
python manage.py createsuperuser

# 7. Run the development server
python manage.py runserver
# open http://127.0.0.1:8000/
```

**Notes**

- Without a valid `OPENAI_API_KEY` the AI recommendations panel falls back to the rule-based `recommend_budget` view — FR13 keeps working even without network access.
- The `.env` file is git-ignored; only `.env.example` is committed.
- For production, set `DEBUG = False` in `settings.py` and run with a real web server (e.g. gunicorn + nginx).

---

## 4. Video

**URL:** `[paste YouTube or Vimeo link here]`

**Duration target:** 04:00 – 05:00 min.

**Structure** — everyone must appear on camera at some point:

| Time | Segment | Presenter | Content |
|---|---|---|---|
| 00:00 – 01:00 | **Pitch** | _[one team member]_ | Team members · project name · problem · solution · where we are / where we want to go |
| 01:00 – 02:00 | **Requirements overview** | _[team member]_ | Brief explanation (not read aloud) of the seven requirements delivered this sprint |
| 02:00 – 04:00 | **Functionality evidence** | _[team members]_ | Live demo — emphasis on FR12 (alerts triggered), FR14 (comparison view), FR24/FR25 (downloadable PDF/Excel), FR27 (AI recommendation appearing after a real OpenAI call) |
| 04:00 – 05:00 | **PO / users perception** | _[team member + 1-2 external users]_ | Screen-recorded or in-person quotes from the Product Owner and at least one potential user |

---

## 5. Project Management

### 5.1. Backlog — Sprint 3

All Sprint 3 stories now include **acceptance criteria** (new requirement in Deliverable 3). Status as of end-of-sprint.

#### FR1 — Register user  (hardened)
- **Issue:** `EcoSmart-Budget #2`
- **Responsible:** David Cuadros
- **Status:** Done
- **Description:** Allow a new person to create an EcoSmart Budget account with a unique username, a valid email, and a secure password.
- **Acceptance criteria:**
  - Given a user on `/signup/`, when they submit a valid form, then a new `User` record is created with `password` stored via `django.contrib.auth.hashers.make_password` (not plain text).
  - The email field is unique — re-registering with the same email returns a form error in Spanish.
  - All POST requests include a valid CSRF token or are rejected with 403.
  - Invalid passwords (< 8 characters, all numeric, too common) are rejected using Django's default validators.

#### FR2 — Authenticate user  (hardened)
- **Issue:** `EcoSmart-Budget #4`
- **Responsible:** David Cuadros
- **Status:** Done
- **Description:** Allow a registered user to log in, keep their session for the configured duration, and log out.
- **Acceptance criteria:**
  - Given valid credentials, when the user submits `/login/`, then `request.user.is_authenticated` becomes `True` and they are redirected to `/`.
  - Given wrong credentials, the login form shows a non-enumerating error ("usuario o contraseña incorrectos" — does **not** reveal which is wrong).
  - All views that require a user are decorated with `@login_required`; unauthenticated access redirects to `/login/?next=...`.
  - Logout clears the session and redirects to `/login/`.

#### FR12 — Trigger budget alerts 
- **Issue:** `EcoSmart-Budget #13`
- **Responsible:** Victor Infante
- **Status:** Done
- **Description:** Notify the user when their spending in a category reaches or exceeds the alert threshold of their monthly budget.
- **Acceptance criteria:**
  - Each `Presupuesto` has an `alert_threshold` field (default 80 %).
  - When `services.alerts.check_and_emit(expense)` runs after creating a `Gasto`, an `Alert` row is created if the sum of `Gasto.amount` for that category/month crosses the threshold and no non-dismissed alert already exists for that budget.
  - The `/alerts/` page lists all non-dismissed alerts for the logged-in user, newest first — colored `#ffc107` per the palette.
  - The user can dismiss an alert — this sets `dismissed=True` and the alert disappears from the list.
  - A visual badge in the top navigation bar shows the count of open alerts.

#### FR13 — Recommend budget distribution 
- **Issue:** `EcoSmart-Budget #14`
- **Responsible:** Miguel Mercado
- **Status:** Done
- **Description:** Propose how the user should split their monthly income across categories based on their recent history.
- **Acceptance criteria:**
  - On `/recommend/`, the user sees a suggested monthly allocation per category, expressed both as a percentage and an absolute amount (based on last month's income).
  - If the user has fewer than two months of history, the recommendation uses the 50/30/20 rule (needs / wants / savings) with sensible defaults.
  - Clicking "Apply" creates or updates the corresponding `Presupuesto` rows for the current month.
  - The suggestion is persisted as a `Recommendation(type="budget", source="rule")` so the history panel can show what was proposed.

#### FR14 — Compare budget performance 
- **Issue:** `EcoSmart-Budget #15`
- **Responsible:** David Cuadros
- **Status:** Done
- **Description:** Show, per category, planned vs. actual spending for the selected month.
- **Acceptance criteria:**
  - `/compare/` renders a horizontal bar chart with two bars per category: `Presupuesto.amount_limit` (planned) and the sum of `Gasto.amount` (actual).
  - Bars over 100 % of budget are rendered in `#dc3545` (rojo / gastos); bars between the `alert_threshold` and 100 % in `#ffc107` (amarillo / alertas); the rest in `#198754` (verde / ingresos).
  - A month selector (default: current month) lets the user pick any past month where they had at least one Presupuesto or Gasto.
  - A summary row shows total planned, total spent, and the variance.

#### FR17 — Analyze spending habits 
- **Issue:** `EcoSmart-Budget #18`
- **Responsible:** Miguel Mercado
- **Status:** Done (marked green in the board)
- **Description:** Surface insights from the user's spending history — most expensive categories, most frequent days, trends.
- **Acceptance criteria:**
  - `/habits/` shows at least three distinct insights derived from the last 3 months of `Gasto` rows:
    1. Top 3 categories by total amount (bar chart).
    2. Weekday distribution (which day of the week concentrates the most spending).
    3. Trend: is the user spending more, less, or the same as the previous month (percentage + arrow icon).
  - Each insight is saved as a `Recommendation(type="habit", source="rule")` and is dismissible.
  - If the user has no expenses yet, the page shows a friendly empty-state instead of breaking.

#### FR24 — Export PDF report 
- **Issue:** `EcoSmart-Budget #25`
- **Responsible:** Victor Infante
- **Status:** Done
- **Description:** Let the user download a PDF report for a chosen period with their income, expenses, and budget status.
- **Acceptance criteria:**
  - From `/exports/`, the user picks a start and end date and clicks "Download PDF".
  - The server returns a `Content-Type: application/pdf` response with a filename like `ecosmart_2026-03_to_2026-04.pdf`.
  - The PDF includes: cover page with the EcoSmart-Budget logo, totals summary, transactions table, per-category breakdown, and a footer with the user's name and generation date.
  - Generation uses `reportlab` and completes in under 5 seconds for up to 1 000 transactions.
  - The response is **not** cached; each click regenerates the PDF fresh.

#### FR25 — Export Excel report 
- **Issue:** `EcoSmart-Budget #26`
- **Responsible:** Miguel Mercado
- **Status:** Done
- **Description:** Let the user download an Excel workbook with their raw data for the chosen period.
- **Acceptance criteria:**
  - "Download Excel" on `/exports/` streams an `.xlsx` file.
  - The workbook contains three sheets: `Transactions` (all `Ingreso` + `Gasto` rows with type, date, amount, category, notes), `Budgets` (all `Presupuesto` rows for the period), and `Summary` (totals by category and by month).
  - Column headers are styled (bold, filled with `#0c5aa0`) and amounts are formatted with the `$#,##0` number format.
  - Uses `openpyxl`; filename pattern matches the PDF export.

#### FR27 — Generate AI recommendations 
- **Issue:** `EcoSmart-Budget #28`
- **Responsible:** David Cuadros
- **Status:** Done
- **Description:** Use OpenAI to generate personalized, natural-language tips based on the user's financial situation.
- **Acceptance criteria:**
  - `/recommend/ai/` calls `services.ai.generate_recs(user)` which builds a prompt from the last 30 days of transactions and budgets and sends it to `gpt-4o-mini` via the `openai` Python client.
  - The response (3–5 bullet points in Spanish) is stored as a `Recommendation(type="ai", source="openai")` and shown on the page.
  - Calls are throttled — if a non-dismissed AI recommendation generated less than 24 hours ago exists, the cached one is returned instead of hitting the API.
  - If the `OPENAI_API_KEY` is missing or the API returns an error, the page falls back to the rule-based FR13 recommendation and logs the error without crashing.
  - No transaction descriptions containing PII (e.g. account numbers) are sent to the API — the prompt uses only category names and aggregated amounts.

### 5.2. Weekly meetings

> **Fill in with the real meeting logs taken during the sprint.**



### 5.3. Sprint 3 Retrospective

Held on _[date]_, after the Sprint Review.

#### What should we **continue** to do? (best practices)
- Keeping Issues tied to a single FR — makes the board and this backlog readable.
- Pair-reviewing pull requests before merging; catches bugs early, especially in the new `services/` modules.
- Writing tests that hit real fixtures before closing an Issue.
- Protecting the `main` branch — work happens on `feat/*` and `fix/*` branches.

#### What should we **start** doing? (process improvements)
- Writing acceptance criteria **before** starting implementation, not at the end — Sprint 3 was the first time we did this and it saved us rework.
- Storing secrets (`OPENAI_API_KEY`, `DJANGO_SECRET_KEY`) exclusively in `.env` instead of occasionally hard-coding during dev.
- Running migrations as the first step on any PR that touches `models.py` so reviewers can pull and test without surprises.
- Keeping a shared doc with the OpenAI prompt templates so the whole team can refine them.

#### What should we **stop** doing? (process problems / bottlenecks)
- Marking stories "Done" before the acceptance criteria are fully tested — this almost bit us on FR24.
- Writing monolithic views that mix business logic and template rendering — the new `services/` pattern fixed this, we should not regress.
- Committing directly to `main` for "small fixes".
- Leaving commented-out code in PRs — either keep it and explain it, or delete it.

---


---

## Appendix — Summary of changes since Deliverable 2

| Area | Added | Changed | Removed |
|---|---|---|---|
| **Deployment** | `OpenAI API` external node; `.env` file; `services/` sub-package; 4 new libraries in `requirements.txt`; 2 new DB tables | — | — |
| **Components** | 7 new provided interfaces on `budget`; `OpenAI API` external component | `accounts` hardened internally | — |
| **Data model** | `Alert`, `Recommendation` entities; `Presupuesto 1:N Alert`; `User 1:N Alert` / `Recommendation` | — | — |
| **Implementation** | 5 new templates; 5 new views + 2 export endpoints; `services/ai.py`, `exporters.py`, `alerts.py`; 2 new model classes | `accounts/views.py` hardened | — |
| **Requirements** | Acceptance criteria for every Sprint 3 story (new deliverable artifact) | — | — |
| **Corporate image** | Logo, slogan, and 20-color palette introduced | — | — |



