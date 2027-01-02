# WorkNexa

WorkNexa is an HR management system (HRMS) for a single company, covering the employee lifecycle from job application to payroll, performance and learning. It is a portfolio project, built by one developer, one main module at a time.

Items marked **(proposed)** were not decided in the initial Q&A. They are suggested defaults to confirm.

## At a glance

| Topic | Decision |
|---|---|
| Purpose | Portfolio / demo |
| Team | Solo developer |
| Companies supported | One |
| Platforms | Web app and mobile app |
| Architecture | 5 main modules, each a microservice with its own API and database; 12 sub modules, each with its own UI |
| Web | Angular |
| Mobile | Angular with Capacitor |
| API | Java with Spring Boot **(framework proposed)** |
| Database | PostgreSQL, one database per main module |
| Login | Keycloak |
| Events between services | Kafka |
| Code | One repository |
| Hosting | Runs directly on a Mac during development; Docker support in the final phase; cloud to be chosen later |
| Payroll rules | Generic: configurable earnings and deductions, no country-specific tax rules |
| Notifications | In-app and mobile push |

## Users

Roles are built in. An HR admin can change what each role is allowed to do, except Super admin, but cannot create new roles.

| Role | Main uses |
|---|---|
| Super admin | The developer. Full access to every module, record and setting, with no restrictions or policies applied |
| HR admin | Manages employees, hiring, payroll, policies and all settings |
| Manager | Approves requests, reviews the team, takes part in interviews |
| Employee | Manages own profile, leave, attendance, payslips, goals, courses and claims |
| Candidate | Browses jobs, applies and tracks applications |

### Super admin rules

- Skips every permission check, approval step and module policy, such as claim limits or location checks.
- Always has full access. The role does not appear in the permission screens, so nobody can reduce it by mistake.

**(proposed)** Safeguards that do not limit what a super admin can do:

- Only a super admin can give the role to someone else. HR admins cannot see or assign it.
- Super admin actions are still written to the audit log.
- The super admin signs in through Keycloak like everyone else. The first account is created during setup, and its password is never stored in the code.

## Modules

WorkNexa has 5 main modules containing 12 sub modules.

| # | Main module | Sub modules |
|---|---|---|
| 1 | Platform | HRMS Platform, Administration |
| 2 | Core HR | Employee Records, Onboarding, Offboarding |
| 3 | Payroll and Time Management | Leave, Attendance, Payroll |
| 4 | Recruitment | Recruitment |
| 5 | Talent | Performance Management, Learning and Development, Employee Engagement and Benefits |

### 1. Platform

#### 1.1 HRMS Platform

The container that hosts every other module.

The page layout shared by all modules:

```text
+--------------------------------------------------+
| Header: logo, search, notifications, user menu   |
+------------+-------------------------------------+
| Sidebar:   | Page tabs of the sub module         |
| changes    +-------------------------------------+
| with the   | Dynamic container:                  |
| module     | the selected page                   |
+------------+-------------------------------------+
| Footer: links, policies, copyright               |
+--------------------------------------------------+
```

The header and footer stay in place. Opening a module changes the sidebar to that module's menu and loads its UI into the dynamic container, without a full page reload. HRMS Platform draws the sidebar and header; each module supplies only its menu items and page content.

##### Navigation

```text
Main sidebar                          Module sidebar (example: Core HR)
------------                          ---------------------------------
Dashboard                             < Back to Main Module
Administration                        Employee Records
Core HR                   ------->    Onboarding
Payroll and Time Management           Offboarding
Recruitment                           Reports
Talent                                Audits
Overall Settings (super admin only)   Core Settings
```

- The main sidebar lists the main modules. Platform is the container itself, so its Administration sub module appears in its place.
- Opening a main module shows its sub modules in the sidebar. Administration and Recruitment have nothing further to choose between, so their sidebars list their own sections instead, such as Users and Approvals, or Jobs and Interviews.
- Users see only what their role can access.
- Clicking a sub module opens it in the dynamic container, with its pages shown as tabs. For example, Payroll could have the tabs Salary Structures, Employee Salaries, Payroll Runs, Payslips and My Payslips.
- **(proposed)** Reports, Audits and Settings come last in every main module's sidebar and cover all of its sub modules. Settings has two tabs: Access and approval, and Other common settings.

##### Pages

| Page | What it offers | Who can open it |
|---|---|---|
| Login | Sign-in through Keycloak | Everyone |
| Dashboard | Tiles and widgets summarising all modules | All roles except Candidate |
| Notifications | Full list with read/unread status and filters | Every signed-in user, own notifications only |
| My account | Own password, two-step sign-in and preferences | Every signed-in user, own account only |
| Help and policies | Company policies, FAQs and footer links | Everyone |
| Overall Settings | System-wide options | Super admin only |

There is no combined approvals page. Approvals are handled inside each module.

##### Dashboard

- **Tiles:** a title with a count or number.
- **Widgets:** lists, calendars, cards, graphs, bar charts and pie charts, where they suit the data.
- Both summarise data from all modules, and show only what the user's role may see.
- An HR admin chooses the tiles and widgets for each role, from the Administration module. Everyone in a role sees the same layout.

| Area | Tiles (number) | Widgets |
|---|---|---|
| Administration | Active users, assets assigned | Pie: assets by status |
| Core HR | Total employees, new joiners, people leaving, pending change requests | Bar: headcount by department; graph: joiners and leavers |
| Payroll and Time Management | Present today, on leave today, my leave balance, monthly payroll cost | Calendar: leave and holidays; graph: attendance trend; bar: payroll cost by department |
| Recruitment | Open jobs, new applications, interviews today | Bar: candidates by stage; list: upcoming interviews |
| Talent | Reviews pending, courses in progress, certificates expiring, claims pending | Pie: rating distribution; cards: announcements; list: birthdays and anniversaries |

What each role sees by default:

- **Super admin and HR admin:** company-wide figures.
- **Manager:** own team's figures, without payroll cost.
- **Employee:** own figures only, plus announcements, birthdays and holidays.

##### Header search

Search covers everything: pages, employees, jobs, candidates, courses and requests. Results include only what the user is allowed to see.

##### Candidate portal

Candidates do not use the main layout. They get a simple careers site with a top menu. Its pages are listed under Recruitment.

##### Overall Settings **(contents proposed)**

- Turn modules on or off
- Company logo and main colour
- Sign-in rules: two-step sign-in and automatic sign-out
- Connections to outside services, such as push notifications

#### 1.2 Administration

Its sidebar lists these sections, each with its own page tabs.

| Section | Pages | Main options |
|---|---|---|
| Users | All Users, Login History | Edit, assign role, lock, unlock, reset password |
| Roles and Permissions | Roles, Permission Matrix | Set view, create, edit, delete, approve and export for each page |
| Approvals | Workflows, Delegation | Set approval levels per request type, and a stand-in approver |
| Company Setup | Profile, Departments, Designations, Locations, Holidays | Add, edit, deactivate |
| Assets and Facilities | Assets, Assignments, Requests | Assign, return, mark as damaged, approve requests |
| Dashboard Layout | Layout by Role | Choose tiles and widgets for each role |

- There is no option to add or deactivate users. Onboarding creates an employee's login and Offboarding switches it off. HR can lock an account in an emergency.
- Candidates create their own accounts on the careers site.

#### Administration access

| Role | Access |
|---|---|
| Super admin | Everything |
| HR admin | Everything, except seeing or assigning the Super admin role |
| Manager | Own team's assets, and approving own team's asset requests |
| Employee | Own assets, and making asset or facility requests |
| Candidate | None |

### 2. Core HR

Employees are added only through Onboarding and deactivated only through Offboarding. Employee Records is for viewing and editing them in between.

#### 2.1 Employee Records

| Page | Main options |
|---|---|
| Employee Directory | Search, filter, view contact details |
| Employees | View, edit, export. No add or deactivate |
| My Profile | View own details, request a change |
| Change Requests | Approve or reject requests from all of Core HR: profile changes, onboarding and offboarding |
| Documents | Upload, download, verify, set expiry date |
| Job History | Record promotions, transfers and manager changes |
| Organisation Chart | View reporting lines by team or department |

Departments and designations are managed in Administration, under Company Setup.

#### 2.2 Onboarding

Starts when an offer is accepted in Recruitment. HR can also start it directly for someone hired another way.

| Page | Main options |
|---|---|
| New Joiners | Start onboarding, set joining date, record assets handed over, track progress |
| My Onboarding | Fill in details, upload documents |
| Document Verification | Approve, reject, ask for re-upload |

When onboarding is approved in Change Requests, the person becomes an active employee.

#### 2.3 Offboarding

Starts when an employee resigns, or when HR starts an exit.

| Page | Main options |
|---|---|
| My Resignation | Submit, withdraw, view last working day |
| Leavers | Start an exit, adjust the notice period, track progress |
| Clearance | Asset return, handover, access removal |
| Exit Interviews | Schedule, record feedback |

Resignations and exits are approved in Change Requests. The employee is deactivated once clearance is complete and the last working day has passed. Their records are kept.

#### Core HR access

| Role | Employee Records | Onboarding | Offboarding |
|---|---|---|---|
| Super admin | Everything | Everything | Everything |
| HR admin | Everything | Everything | Everything |
| Manager | View own team, approve their change requests | View own team's joiners | Approve own team's exits, complete their clearance |
| Employee | Directory, chart, own profile and documents | Own onboarding, while joining | Own resignation |
| Candidate | None | Own onboarding, after accepting an offer | None |

### 3. Payroll and Time Management

#### 3.1 Leave

| Page | Main options |
|---|---|
| My Leave | Apply, attach a document, cancel, view own balance and history |
| Team Leave | See who is off and when |
| Leave Requests | Approve or reject leave and cancellation requests, comment |
| Balances | View all balances, adjust with a reason |
| Leave Calendar | Leave and holidays by month, filter by team or department |

- Leave types and accrual rules are set in Settings. Holidays come from Company Setup in Administration.
- A request cannot exceed the balance unless the leave type allows it.
- Cancelling leave:
  - **Waiting for approval:** the employee cancels it straight away.
  - **Approved, not started:** the employee asks to cancel, and the approver confirms in Leave Requests.
  - **Already started:** only the remaining days can be cancelled, with approval.
  - Cancelled days go back to the balance, and the request stays in the history as Cancelled.

#### 3.2 Attendance

| Page | Main options |
|---|---|
| My Attendance | Check in and out, view own history |
| Team Attendance | Present, absent, late and on leave, by day. HR admin can edit an entry, with a reason |
| Shifts | Create shifts, assign to employees or teams |
| Overtime | Submit, approve, reject |

- Check-in works on web and mobile. Mobile check-in also verifies the location against the office locations.
- Approved leave shows as leave in attendance, not as an absence.

#### 3.3 Payroll

| Page | Main options |
|---|---|
| Salary Structures | Create, edit, set earnings and deductions |
| Employee Salaries | Assign a structure, revise salary, view history |
| Payroll Runs | Calculate the month, review, submit for approval, lock |
| Payslips | Publish, search, download as PDF |
| My Payslips | View and download own payslips |

- A run uses approved unpaid leave, overtime, attendance and expense claims.
- A locked run cannot be edited. Later corrections go into the next month.
- New joiners and leavers are paid for the days they worked that month.
- WorkNexa calculates pay but does not transfer money.

#### Payroll and Time Management access

| Role | Leave | Attendance | Payroll |
|---|---|---|---|
| Super admin | Everything | Everything | Everything |
| HR admin | Everything | Everything | Everything |
| Manager | Own leave, view and approve own team's | Own attendance, view and approve own team's, assign team shifts | Own payslips only |
| Employee | Own leave, Leave Calendar for own team | Own attendance and overtime | Own payslips only |
| Candidate | None | None | None |

### 4. Recruitment

#### 4.1 Recruitment

Its sidebar lists these sections, each with its own page tabs.

| Section | Page | Main options |
|---|---|---|
| Jobs | Job Requests | Manager asks to hire; HR approves or rejects |
| Jobs | Job Posts | Create, edit, publish, close, copy |
| Candidates | Applications | Filter, view resume, shortlist, reject, move stage |
| Candidates | Pipeline Board | Drag candidates between stages |
| Candidates | Talent Pool | Keep good past candidates for future jobs |
| Interviews | Schedule | Set date, interviewers, and online or in person |
| Interviews | My Interviews | View own interviews, give scores and feedback |
| Offers | Offers | Create, submit for approval, send, withdraw |
| Offers | Offer Templates | Create and edit letter templates |

- A job can be published only after its job request is approved.
- Default stages are Applied, Shortlisted, Interview, Offer and Hired, plus Rejected. HR can change them in Settings.
- Accepting an offer starts Onboarding in Core HR automatically.

#### Candidate portal pages

| Page | Main options |
|---|---|
| Jobs | Search, filter, view details, apply |
| My Applications | Track status, withdraw |
| My Interviews | View date, place or link |
| My Offers | View, accept, decline |
| My Profile | Edit details, upload resume |

Anyone can browse jobs. Applying needs a candidate account.

#### Recruitment access

| Role | Access |
|---|---|
| Super admin | Everything |
| HR admin | Everything |
| Manager | Request a hire, view candidates for own team's jobs, interview, approve offers if set as an approver |
| Employee | Only interviews they are assigned to |
| Candidate | Candidate portal only, own data |

### 5. Talent

#### 5.1 Performance Management

| Page | Main options |
|---|---|
| My Goals | Add, update progress, mark complete |
| Team Goals | Assign, approve, comment |
| Review Cycles | Create, set dates and participants, open, close |
| My Reviews | Self review, 360-degree feedback for others, view own result |
| Team Reviews | Rate and comment, submit final rating |

- Goals can be measured with KPIs.
- Employees see their final rating only after the review cycle closes.
- Whoever gives 360-degree feedback stays hidden from the employee, but HR can see it.

#### 5.2 Learning and Development

| Page | Main options |
|---|---|
| Course Catalogue | Search, view details, enrol |
| My Learning | Continue a course, take quizzes, view progress |
| Manage Courses | Create, edit, publish, add lessons and quizzes, assign |
| Skill Matrix | Rate skills, see gaps by team |
| Certificates | Upload, download, see expiry dates |

- Reminders are sent before a certificate expires.

#### 5.3 Employee Engagement and Benefits

| Page | Main options |
|---|---|
| Announcements | Read; HR posts, schedules, pins |
| Surveys and Polls | Answer; HR creates and views results |
| Recognition | Give kudos and badges, view reward points |
| Benefits | View plans, enrol; HR manages plans |
| My Claims | Submit an expense with a receipt, track, cancel |
| Claim Requests | Approve, reject, comment |

- Birthdays and work anniversaries appear on the dashboard.
- Anonymous survey answers are stored without a name, so not even the super admin can see who wrote them.
- Approved claims are paid through the next payroll run.

#### Talent access

| Role | Performance | Learning | Engagement and Benefits |
|---|---|---|---|
| Super admin | Everything | Everything | Everything |
| HR admin | Everything | Everything | Everything |
| Manager | Own, plus own team's goals and reviews | Own, plus own team's progress and skills | Own, plus approve own team's claims |
| Employee | Own goals and reviews, feedback when asked | Own courses, skills and certificates | Own claims and benefits, surveys, kudos |
| Candidate | None | None | None |

### Standard sections in every main module

System Administration and Configuration is not a separate module. Instead, every main module has the same three sections alongside its sub modules:

1. **Configuration**
   - **Access and approval:** what each role can do in this module, and the approval levels for its request types
   - **Other common settings:** the module's own options and defaults
2. **Reports:** reports on this module's data
3. **Audits:** who changed what in this module, and when

These sections are shown only to roles with permission to see them.

The Administration module covers the same three areas across all modules: central configuration, cross-module reports and the full audit log.

#### Examples by sub module

| Sub module | Access and approval | Other common settings | Reports |
|---|---|---|---|
| HRMS Platform | Who sees which tiles and widgets | Dashboard layout (in Administration), system-wide options (Overall Settings) | Logins, notification delivery |
| Administration | Who can change roles and workflows | Company defaults, asset categories | Users by role, asset allocation |
| Employee Records | Profile change approval | Required fields, document types | Headcount, joiners and leavers |
| Leave | Leave request approval | Leave types, accrual rules | Leave balances, leave taken |
| Attendance | Overtime approval | Shift rules, office locations | Attendance, late arrivals, overtime |
| Payroll | Payroll run approval | Pay cycle, earnings and deductions | Payroll summary, cost by department |
| Recruitment | Job request and offer approval | Interview stages, offer templates | Hiring pipeline, time to hire |
| Onboarding | Onboarding completion approval | Required documents | Onboarding progress, pending documents |
| Offboarding | Resignation and exit approval | Notice period, clearance items | Leavers by reason, pending clearance |
| Performance Management | Goal and final rating approval | Rating scale, review cycle dates | Rating distribution, goal progress |
| Learning and Development | Course enrolment approval | Course categories, expiry reminders | Course completion, expiring certificates |
| Employee Engagement and Benefits | Expense claim and benefit approval | Claim limits, reward point rules | Survey results, claims by type |

Reports must respect anonymity: survey results never show who gave an anonymous answer.

## Technical design

Architecture, APIs, databases and file structure are covered in a separate document for each module, not here. Until those are written, the decisions so far are kept in [docs/technical-notes.md](docs/technical-notes.md).

- [Phase 1: Foundation](docs/phase-1-foundation.md)

## Tech stack

Angular, Capacitor, Java, PostgreSQL, Keycloak, Kafka, Docker, PrimeNG and Playwright are decided. Everything else, and all version numbers, are **(proposed)**. Versions were checked on 28 December 2026. Use the latest patch release of each when setting up.

### Web

| Purpose | Technology | Version |
|---|---|---|
| Framework | Angular with TypeScript | 22 |
| Loading module UIs into the dynamic container | Native Federation | 22 |
| UI components | PrimeNG, with PrimeUI themes and PrimeIcons | 22 |
| State | Angular signals, with RxJS for async streams | Included / 7 |
| Sign-in | angular-auth-oidc-client | 22 |
| Charts | Chart.js | Latest stable |
| Build runtime | Node.js | 24 LTS |

### Mobile

| Purpose | Technology | Version |
|---|---|---|
| App wrapper | Capacitor | 9 |
| Push notifications | Capacitor Push Notifications with Firebase Cloud Messaging | 9 |
| Location check-in | Capacitor Geolocation | 9 |

### Services

| Purpose | Technology | Version |
|---|---|---|
| Language | Java | 25 LTS |
| Framework | Spring Boot | 4.2 |
| API gateway | Spring Cloud Gateway | Spring Cloud 2026.0 |
| Keeping sub-groups separate inside a service | Spring Modulith | 2.2 |
| Security | Spring Security, checking Keycloak tokens | Managed by Spring Boot |
| Data access | Spring Data JPA with Hibernate | Managed by Spring Boot |
| Database changes | Flyway | Managed by Spring Boot |
| Messaging | Spring for Apache Kafka | Managed by Spring Boot |
| API documentation | OpenAPI with springdoc | Latest compatible |
| PDF payslips and offers | OpenPDF | Latest stable |
| Excel report export | Apache POI | Latest stable |
| Build | Maven, through the Maven Wrapper | Latest stable |

### Data and infrastructure

| Purpose | Technology | Version |
|---|---|---|
| Database | PostgreSQL | 18 |
| Event broker | Apache Kafka, single node for local use | 4.4 |
| Identity | Keycloak | 26.8 |
| Local development (macOS) | Homebrew and direct downloads, without Docker | Current |
| Packaging, added in phase 7 | Docker with Docker Compose | Current |

### Testing and delivery

| Purpose | Technology |
|---|---|
| All testing: browser tests and direct API tests | Playwright |
| Health checks | Spring Boot Actuator |
| Automated builds | GitHub Actions |

### Things to know

- **PrimeNG licence:** version 22 needs a licence key. The Community License is free for individuals and small organisations that meet its limits, and must be renewed each year. Without a valid key, the app may show a licence notice. Keep the key out of the repository.
- **Testing:** Playwright is the only test tool, so calculation-heavy rules such as payroll and leave accrual are tested through the APIs.
- **PostgreSQL licence:** free and open source, including for production use.
- **iOS:** building the iPhone app needs a Mac with Xcode. Android can be built on Windows.
- **Mobile and Native Federation:** loading module UIs over the network can conflict with app store rules and fails offline. The mobile app should include its module UIs in the build. Test this with one module before building more.

## Build phases

Each phase ends with something that works and can be demonstrated.

| Phase | What gets built | Demo at the end |
|---|---|---|
| 1. Foundation | Local setup, login, page layout, sidebar and tabs, empty dashboard | Signing in and moving between modules |
| 2. Administration | Users, permissions, approvals, company setup, assets, audit log | Changing what a role can see |
| 3. Core HR | Onboarding, Employee Records, Offboarding | Taking someone from joining to leaving |
| 4. Payroll and Time Management | Leave, Attendance, then Payroll; first mobile app | Applying for leave on a phone and seeing it on a payslip |
| 5. Recruitment | Jobs, candidates, interviews, offers, candidate portal | A candidate applying, being hired and starting onboarding |
| 6. Talent | Performance, Learning, Engagement and Benefits | A review cycle, a course and a paid expense claim |
| 7. Finishing | Full dashboard, search across everything, cross-module reports, Docker support | The complete product, started with Docker Compose |

- Each phase starts with a technical document for that main module.
- Each phase includes the main module's own Reports, Audits and Settings. The shared screens for access, approvals and audits are built in phase 2 and reused.
- The dashboard and search grow with each phase, and phase 7 completes them.
- Phases 1 to 6 run without Docker. Addresses and passwords are kept in settings, so phase 7 can add Docker without changing the code.
- In phase 3, HR starts onboarding directly. Phase 5 connects accepted offers to it.

## Not in the first version

- Support for multiple companies
- Country-specific tax and statutory payroll rules
- Email, SMS and WhatsApp notifications
- Admin-created custom roles
- Cloud hosting

## Risks

- **Scope:** twelve sub module UIs and five services are a lot for one person. Finish each phase before starting the next.
- **Local resources:** PostgreSQL, Kafka, Keycloak and five Java services will not all fit comfortably on the 8 GB development Mac. Run only the services being worked on. Running the whole product in Docker in phase 7 will probably need a machine with more memory.
- **Super admin account:** anyone who gets into it can see and change everything. Use a strong password and two-step sign-in, and keep the number of super admins to a minimum.
- **Sensitive data:** salaries, documents and location need strict access checks. Demos should use made-up data only.

## Open questions

1. **Email:** it was not selected, but password resets, account verification and offers to candidates normally rely on it. Should basic email be added?
2. **Candidates on mobile:** should they use the mobile app, or only the web careers page?
3. **Mobile scope:** should the mobile app include every module, or only employee and manager self-service?
4. **File storage:** where should resumes, employee documents and payslips be kept?
5. **Languages:** is English enough for the first version?
6. **Target date:** is there a deadline for the first demo?
