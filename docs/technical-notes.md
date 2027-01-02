# WorkNexa technical notes

Technical decisions made while planning [WorkNexa](../PROJECT.md). They are the starting point for each module's own technical document. Items marked **(proposed)** are still to be confirmed.

## Architecture

```mermaid
flowchart TD
    Web[Web browser] --> Shell[HRMS Platform container]
    Mobile[Capacitor mobile app] --> Shell
    Shell --> UI[Module UIs]
    Shell --> KC[Keycloak]
    UI --> GW[API gateway]
    GW --> API[5 service APIs]
    API --> DB[(One database per service)]
    API <--> Kafka[Kafka]
```

### Rules

- Each module has its own UI, which can be deployed on its own.
- Each service has one API and one database, and can be deployed on its own. Modules in the same service are deployed together.
- A service never reads another service's database. It uses that service's API or Kafka events.
- Inside a service, each sub-group has its own Java package and database schema, and does not query another sub-group's tables directly. This keeps a later split possible, for example moving Payroll into its own service.
- Keycloak handles sign-in. Every API checks the user's token and permissions itself. For a super admin, it checks the token and then skips permission, approval and policy checks, using one shared piece of code.
- Permissions and approval steps are held once, in the Platform service. They can be edited from Administration or from the module's own Configuration section.

### Services

| Service | API | Database | UI modules served |
|---|---|---|---|
| Platform | `platform-api` | `worknexa_platform` | HRMS Platform, Administration |
| Core HR | `core-hr-api` | `worknexa_core_hr` | Employee Records, Onboarding, Offboarding |
| Payroll and Time Management | `payroll-time-api` | `worknexa_payroll_time` | Leave, Attendance, Payroll |
| Recruitment | `recruitment-api` | `worknexa_recruitment` | Recruitment |
| Talent | `talent-api` | `worknexa_talent` | Performance Management, Learning and Development, Employee Engagement and Benefits |

### API and database sub-groups

Table names are a starting point, not the final design. Each module also keeps its own `settings` table. Permissions, approval workflows and audit logs carry the module's name, so each module can show only its own.

#### Platform

| Sub-group | API path | DB schema | Main tables |
|---|---|---|---|
| Dashboard | `/api/platform/dashboard` | `dashboard` | widgets, role_widgets |
| Notifications | `/api/platform/notifications` | `notification` | notifications, device_tokens |
| Access | `/api/admin/access` | `access` | user_profiles, roles, permissions, role_permissions |
| Approvals | `/api/admin/approvals` | `approval` | workflows, workflow_steps, requests, actions |
| Company setup | `/api/admin/company` | `company` | company_profile, departments, designations, holidays |
| Assets | `/api/admin/assets` | `asset` | assets, assignments, facility_requests |
| Audit and reports | `/api/admin/audit` | `audit` | audit_logs, report_definitions |

#### Core HR

| Sub-group | API path | DB schema | Main tables |
|---|---|---|---|
| Employee Records | `/api/employees` | `employee` | employees, contacts, job_history, reporting_lines, documents |
| Onboarding | `/api/onboarding` | `onboarding` | onboarding_cases, submitted_documents, asset_handovers |
| Offboarding | `/api/offboarding` | `offboarding` | exit_cases, clearance_items, exit_interviews |
| Change requests | `/api/change-requests` | `change_request` | change_requests (profile, onboarding and offboarding) |

#### Payroll and Time Management

| Sub-group | API path | DB schema | Main tables |
|---|---|---|---|
| Leave | `/api/leave` | `leave` | leave_types, balances, requests, accrual_rules |
| Attendance | `/api/attendance` | `attendance` | check_ins, shifts, shift_assignments, overtime, office_locations |
| Payroll | `/api/payroll` | `payroll` | salary_structures, components, employee_salaries, payroll_runs, payslips |

#### Recruitment

| Sub-group | API path | DB schema | Main tables |
|---|---|---|---|
| Jobs and careers page | `/api/recruitment/jobs` | `job` | job_posts, pipeline_stages |
| Candidates | `/api/recruitment/candidates` | `candidate` | candidates, resumes, applications |
| Interviews | `/api/recruitment/interviews` | `interview` | interviews, interviewers, feedback |
| Offers | `/api/recruitment/offers` | `offer` | offer_templates, offers |

#### Talent

| Sub-group | API path | DB schema | Main tables |
|---|---|---|---|
| Performance | `/api/performance` | `performance` | goals, kpis, review_cycles, reviews, ratings |
| Learning | `/api/learning` | `learning` | courses, enrolments, quizzes, skills, certificates |
| Engagement | `/api/engagement` | `engagement` | announcements, surveys, responses, recognitions, reward_points |
| Benefits | `/api/benefits` | `benefit` | benefit_plans, enrolments, expense_claims |

### Data ownership

- **Departments, designations and holidays:** held only in Platform's `company` schema. Other services store the ID.
- **Employee data:** owned by Core HR. Other services keep a small read-only copy (ID, name, department, manager), updated through Kafka.
- **Approvals:** Platform runs the approval steps. The module that made the request updates its own record with the result.
- **Passwords:** held by Keycloak in its own separate database.

### Proposed technical choices

- **Combining UIs:** Native Federation, so HRMS Platform loads each module's UI into the dynamic container at runtime.
- **API gateway:** Spring Cloud Gateway as the single entry point.
- **Login page:** a WorkNexa-themed Keycloak page, so the app never handles passwords.
- **Notifications:** owned by the Platform service, which listens to Kafka events.
- **Local databases:** one PostgreSQL server on the Mac, holding a separate database and login per service.
- **Docker:** not used during development. Docker support is added in the final phase.

### Example events

| Event | Sent by | Used by |
|---|---|---|
| Offer accepted | Recruitment | Core HR (starts onboarding) |
| Employee created or updated | Core HR | Platform, Payroll and Time Management, Recruitment, Talent |
| Approval requested | Any service | Platform |
| Approval completed | Platform | The service that made the request |
| Expense claim approved | Talent | Payroll and Time Management (payroll) |
| Audit event | Any service | Platform |

## Standard sections: where the data is kept

**(proposed)** Where the data is kept, so that nothing is stored twice:

| Section | Stored in | How it works |
|---|---|---|
| Access and approval | Platform service | The module shows and edits only its own part, through Platform's API |
| Other common settings | The module's own schema | Administration edits them through the module's API |
| Reports | The module's own schema | The module's API produces its reports |
| Audits | Platform service | Modules send audit events through Kafka; each module shows the log filtered to itself |

Header search: each service provides its own search, and the results are combined.

## Repository layout (proposed)

```text
HR-Application/
├── PROJECT.md
├── docs/              technical documents
├── ui/                one Angular workspace
│   └── projects/      12 apps, one per sub module, plus shared-ui
│       ├── hrms-platform/
│       ├── employee-records/
│       ├── shared-ui/
│       └── ...
├── services/          5 Spring Boot services and the gateway
│   ├── gateway/
│   ├── platform/
│   ├── core-hr/
│   ├── payroll-time/
│   ├── recruitment/
│   └── talent/
├── mobile/            Capacitor project
├── e2e/               Playwright checks
└── infrastructure/    PostgreSQL and Keycloak setup; Docker files in phase 7
```
