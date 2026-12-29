# Phase 1: Foundation

Technical document for the first build phase of [WorkNexa](../PROJECT.md). It turns the decisions in [technical-notes.md](technical-notes.md) into steps to build.

**Status:** planned. The steps have not been run yet. Versions and setup options were checked on 29 December 2026. Correct this document whenever a step turns out differently in practice.

## How to use this document

Work through the steps in order. Each one has three parts:

- **Why:** what the step is for, and what would go wrong without it.
- **Do:** what to create or run.
- **Check:** how to know it worked. Do not start the next step until this passes.

| Part | Steps | Result |
|---|---|---|
| A. Prepare | 1 to 3 | Tools, folders and local servers are ready |
| B. Sign-in | 4 to 5 | Keycloak knows the five roles and test users |
| C. Platform service | 6 to 9 | An API that knows who you are and which menu you get |
| D. Web app | 10 to 14 | Layout, sidebar, tabs, and one sub module loaded into the container |
| E. Finish | 15 to 16 | Automatic checks and a clean first release |

## Goal

At the end of Phase 1, each of the five kinds of user can sign in. Everyone except a candidate sees the WorkNexa layout with a sidebar that matches their role, and can move between modules.

### Included

- Local environment in Docker
- Sign-in and sign-out through Keycloak
- Five roles: super admin, HR admin, manager, employee, candidate
- Header, sidebar, page tabs, dynamic container and footer
- Sidebar that switches between the main menu and a main module's menu
- Employee Records as the first separately loaded sub module, with placeholder pages
- Platform API, with its database and menu
- Playwright checks

### Not included

| Item | Phase |
|---|---|
| Editing users, permissions and approvals | 2 |
| Real employee data and pages | 3 |
| Mobile app | 4 |
| Candidate portal pages and candidate sign-up | 5 |
| Working search, dashboard tiles and notifications | Grow from phase 2, complete in 7 |

In Phase 1, the search box and notification bell are visible but inactive, and the dashboard is empty.

## Design

### How the parts connect

```mermaid
flowchart LR
    B[Browser] -->|1. sign in| K[Keycloak :8180]
    B -->|2. load layout| S[HRMS Platform UI :4200]
    S -->|3. load sub module| E[Employee Records UI :4201]
    S -->|4. API calls with token| G[API gateway :8080]
    G --> P[Platform API :8081]
    P --> D[(WorkNexa_Platform :1433)]
```

### Ports

| Part | Port | Runs in |
|---|---|---|
| HRMS Platform UI | 4200 | Terminal |
| Employee Records UI | 4201 | Terminal |
| API gateway | 8080 | Terminal |
| Platform API | 8081 | Terminal |
| Keycloak | 8180 | Docker |
| SQL Server | 1433 | Docker |
| Kafka | 9092 | Docker, off by default |

Later sub module UIs use 4202 onwards, and later services 8082 onwards.

### Decisions for this phase

| Decision | Reason |
|---|---|
| Java services and Angular apps run in terminals, not in Docker | Faster restarts and easier debugging. Everything also uses the same Keycloak address, which avoids token errors |
| Keycloak uses its built-in development database | One less thing to set up. It must move to its own SQL Server database before any public release |
| Kafka is defined but off by default | Nothing sends events until Phase 2, and leaving it off saves memory |
| Keycloak stores who has which role; the Platform database stores what a role can see | Sign-in and permissions stay separate, and Phase 2 can make permissions editable |
| Employee Records is the test sub module | It becomes the real one in Phase 3, so nothing is thrown away |

### Folder structure

```text
HR-Application/
├── PROJECT.md
├── docs/
├── infrastructure/
│   ├── compose.yaml
│   ├── .env.example           names of the settings, no real values
│   ├── .env                   real values, never committed
│   ├── sqlserver/init.sql
│   └── keycloak/
│       ├── worknexa-realm.json
│       └── themes/worknexa/
├── services/
│   ├── gateway/
│   └── platform/
├── ui/                        one Angular workspace
│   └── projects/
│       ├── hrms-platform/
│       ├── employee-records/
│       └── shared-ui/
└── e2e/                       Playwright checks
```

### Role codes

The same codes are used in Keycloak, the APIs and the web app.

| Role | Code |
|---|---|
| Super admin | `super_admin` |
| HR admin | `hr_admin` |
| Manager | `manager` |
| Employee | `employee` |
| Candidate | `candidate` |

### Menu by role

| Menu item | Super admin | HR admin | Manager | Employee |
|---|---|---|---|---|
| Dashboard | Yes | Yes | Yes | Yes |
| Administration | Yes | Yes | Yes | Yes |
| Core HR | Yes | Yes | Yes | Yes |
| Payroll and Time Management | Yes | Yes | Yes | Yes |
| Recruitment | Yes | Yes | Yes | Yes |
| Talent | Yes | Yes | Yes | Yes |
| Reports, Audits and Settings in each module | Yes | Yes | No | No |
| Overall Settings | Yes | No | No | No |

Managers and employees see fewer sections inside each module. For example, in Administration they see only Assets and Facilities. A candidate gets no menu and goes to a placeholder careers page.

## Part A: Prepare

### Step 1: Install and check the tools

**Why:** Java 25 is the only required tool that is missing. Checking everything first avoids confusing errors later.

**Do:**

1. Install a Java 25 JDK, such as Eclipse Temurin 25, and point `JAVA_HOME` to it. Java 17 can stay installed.
2. Start Docker Desktop. Allow it about 6 GB of memory, leaving the rest for Java, Angular and the browser.
3. Do not install Maven. Each service includes the Maven Wrapper.
4. Do not use the global `ng` command, which is version 18. This project uses its own Angular 22.

| Tool | Needed | Found on this machine |
|---|---|---|
| Java | 25 | 17, needs installing |
| Node.js | 24.15 or later | 24.18 |
| Docker | Running | Installed, not running when checked |
| Git | Any recent version | 2.51 |

**Check:**

```powershell
java -version
node --version
docker info
```

Java shows 25, Node shows 24, and `docker info` shows no connection error.

### Step 2: Create the folders and protect secrets

**Why:** passwords and the PrimeNG key must never reach Git. Setting the ignore rules before any secret exists makes that certain.

**Do:**

1. Create the folders `infrastructure`, `services` and `e2e`. Step 10 creates `ui`.
2. Create `.gitignore` in the main folder:

```text
# secrets
.env
config.local.json

# build output
node_modules/
dist/
.angular/
target/

# test output
test-results/
playwright-report/
.auth/
```

3. Create `infrastructure/.env.example` with names only. Copy it to `.env` and fill in your own values there:

```text
ACCEPT_EULA=
MSSQL_SA_PASSWORD=
PLATFORM_DB_PASSWORD=
KEYCLOAK_ADMIN_PASSWORD=
TEST_USER_PASSWORD=
```

- `ACCEPT_EULA=Y` accepts Microsoft's SQL Server licence, so read it first.
- SQL Server needs passwords of at least 8 characters, using three of these four: capitals, small letters, numbers, symbols. Avoid `$`, `'` and `"`, which cause trouble in scripts.

**Check:** `git status` lists `.env.example` but not `.env`.

### Step 3: Start the local servers

**Why:** one file describes every server the project needs, so the whole environment starts with one command and is the same every time.

**Do:** create `infrastructure/compose.yaml`:

```yaml
name: worknexa

services:
  sqlserver:
    image: mcr.microsoft.com/mssql/server:2025-CU11-GDR1-ubuntu-24.04
    environment:
      ACCEPT_EULA: ${ACCEPT_EULA}
      MSSQL_SA_PASSWORD: ${MSSQL_SA_PASSWORD}
      MSSQL_MEMORY_LIMIT_MB: "2048"
    ports: ["127.0.0.1:1433:1433"]
    volumes: ["sqlserver-data:/var/opt/mssql"]
    healthcheck:
      test: /opt/mssql-tools18/bin/sqlcmd -C -S localhost -U sa -P "$$MSSQL_SA_PASSWORD" -Q "SELECT 1"
      interval: 10s
      retries: 12
      start_period: 30s

  sql-init:
    image: mcr.microsoft.com/mssql/server:2025-CU11-GDR1-ubuntu-24.04
    depends_on:
      sqlserver: { condition: service_healthy }
    environment:
      MSSQL_SA_PASSWORD: ${MSSQL_SA_PASSWORD}
      PLATFORM_DB_PASSWORD: ${PLATFORM_DB_PASSWORD}
    volumes: ["./sqlserver/init.sql:/init.sql:ro"]
    entrypoint: ["/bin/bash", "-c"]
    command:
      - /opt/mssql-tools18/bin/sqlcmd -C -b -S sqlserver -U sa -P "$$MSSQL_SA_PASSWORD" -v PLATFORM_DB_PASSWORD="$$PLATFORM_DB_PASSWORD" -i /init.sql

  keycloak:
    image: quay.io/keycloak/keycloak:26.8.4
    command: start-dev --import-realm
    environment:
      KC_BOOTSTRAP_ADMIN_USERNAME: admin
      KC_BOOTSTRAP_ADMIN_PASSWORD: ${KEYCLOAK_ADMIN_PASSWORD}
      TEST_USER_PASSWORD: ${TEST_USER_PASSWORD}
    ports: ["127.0.0.1:8180:8080"]
    volumes:
      - keycloak-data:/opt/keycloak/data
      - ./keycloak/worknexa-realm.json:/opt/keycloak/data/import/worknexa-realm.json:ro
      - ./keycloak/themes/worknexa:/opt/keycloak/themes/worknexa:ro

  kafka:
    image: apache/kafka:4.4.0
    profiles: ["events"]
    ports: ["127.0.0.1:9092:9092"]

volumes:
  sqlserver-data:
  keycloak-data:
```

Create `infrastructure/sqlserver/init.sql`. It is safe to run more than once:

```sql
IF DB_ID('WorkNexa_Platform') IS NULL
    CREATE DATABASE WorkNexa_Platform;
GO
IF SUSER_ID('platform_app') IS NULL
    CREATE LOGIN platform_app WITH PASSWORD = '$(PLATFORM_DB_PASSWORD)';
GO
USE WorkNexa_Platform;
GO
IF USER_ID('platform_app') IS NULL
BEGIN
    CREATE USER platform_app FOR LOGIN platform_app;
    ALTER ROLE db_owner ADD MEMBER platform_app;
END
GO
```

- `127.0.0.1` keeps the servers reachable only from this computer.
- Each service gets its own login that can reach only its own database. This enforces the rule that a service never reads another service's data.
- `db_owner` lets Flyway create tables during development. Use a more limited login for any public release.

Start only SQL Server for now. Keycloak needs its settings file from Step 4 first:

```powershell
docker compose -f infrastructure/compose.yaml up -d sqlserver sql-init
```

**Check:** `docker compose -f infrastructure/compose.yaml ps -a` shows `sqlserver` as healthy and `sql-init` as exited with code 0.

## Part B: Sign-in

### Step 4: Set up Keycloak

**Why:** Keycloak handles passwords and sign-in, so WorkNexa never stores a password. Keeping the setup in a file means it can be rebuilt at any time.

**Do:** create `infrastructure/keycloak/worknexa-realm.json` with these settings:

| Setting | Value |
|---|---|
| Realm | `worknexa` |
| Self-registration | Off, until Phase 5 |
| Realm roles | The five role codes |
| Web client | `worknexa-web`, public, standard flow only, PKCE with S256 |
| Redirect address | `http://localhost:4200/*` |
| Web origin | `http://localhost:4200` |
| Token audience | An audience mapper on `worknexa-web` that adds `worknexa-api` |
| Failed sign-ins | Brute force protection on |

Add four test users: `hr.admin`, `manager`, `employee` and `candidate`, each with the matching role. Set their password to `${TEST_USER_PASSWORD}`, which Keycloak fills in from `.env`. Do not put a super admin in this file.

```powershell
docker compose -f infrastructure/compose.yaml up -d keycloak
```

Keycloak imports the file only when the realm does not exist yet. To apply later changes, make them in the admin console as well, or remove the Keycloak volume and start again.

**Check:** open `http://localhost:8180/admin`, sign in as `admin`, and find the `worknexa` realm with five roles and four users.

### Step 5: Create the super admin and the login page style

**Why:** the super admin can see and change everything, so the account is created by hand and never appears in a file. The login page is the first thing people see, so it should look like WorkNexa.

**Do:**

1. In the admin console, open the `worknexa` realm and create your own user.
2. Set a strong password and assign the `super_admin` role.
3. Under required actions, add **Configure OTP**. This asks for an authenticator app at the first sign-in.
4. Create a login theme in `infrastructure/keycloak/themes/worknexa/login`, based on `keycloak.v2`, that changes only the logo and colours.
5. Select `worknexa` as the realm's login theme, and set it in the realm file too.

The `admin` account from Step 4 manages Keycloak itself. It is not a WorkNexa user.

**Check:** open `http://localhost:8180/realms/worknexa/account`. The WorkNexa login page appears, and your super admin can sign in with the authenticator code.

## Part C: Platform service

### Step 6: Create the Platform API

**Why:** the web app needs an API to tell it who is signed in and what they can see. This is also the pattern the other four services will copy.

**Do:** create a project at [start.spring.io](https://start.spring.io) and unpack it into `services/platform`:

| Option | Value |
|---|---|
| Project | Maven |
| Language | Java 25 |
| Spring Boot | 4.2.1 |
| Group and artifact | `com.worknexa`, `platform-api` |
| Dependencies | Spring Web, OAuth2 Resource Server, Spring Data JPA, MS SQL Server Driver, Flyway Migration, Validation, Actuator, Spring Modulith |

Add `springdoc-openapi-starter-webmvc-ui` 3.3.1 for API documentation. Then organise the code by sub-group, not by technical type:

```text
com.worknexa.platform
├── PlatformApplication
├── security        token checks and the current user
└── navigation      menu items and who sees them
```

Main settings in `application.yaml`:

```yaml
server:
  port: 8081
spring:
  datasource:
    url: jdbc:sqlserver://localhost:1433;databaseName=WorkNexa_Platform;encrypt=true;trustServerCertificate=true
    username: platform_app
    password: ${PLATFORM_DB_PASSWORD}
  jpa:
    hibernate:
      ddl-auto: validate
    open-in-view: false
  security:
    oauth2:
      resourceserver:
        jwt:
          issuer-uri: http://localhost:8180/realms/worknexa
          audiences: worknexa-api
```

- `ddl-auto: validate` means Hibernate checks the tables but never changes them. Only Flyway changes the database.
- `trustServerCertificate=true` is for local use only.
- `PLATFORM_DB_PASSWORD` must be set in the terminal before starting the service. Spring Boot does not read the Docker `.env` file.

**Check:** start it with `.\mvnw spring-boot:run` from `services/platform`. `http://localhost:8081/actuator/health` shows `UP`.

### Step 7: Create the menu tables

**Why:** keeping the menu in the database means a new module can be added, or hidden from a role, without changing the web app.

**Do:** add Flyway scripts in `services/platform/src/main/resources/db/migration`:

- `V1__create_navigation.sql` creates the schema `navigation` and two tables.
- `V2__seed_menu.sql` adds the menu from the "Menu by role" table and [PROJECT.md](../PROJECT.md).

`navigation.menu_items`

| Column | Purpose |
|---|---|
| `id` | Primary key |
| `parent_id` | Empty for the main sidebar; otherwise the main module it belongs to |
| `code` | Unique short name, such as `core-hr` |
| `label`, `icon` | What the sidebar shows |
| `route` | Address in the web app |
| `sort_order` | Position in the sidebar |
| `remote_name` | Name of the sub module UI to load; empty if not built yet |
| `available_in_phase` | Shown on the "coming soon" page |

`navigation.menu_item_roles`

| Column | Purpose |
|---|---|
| `menu_item_id` | The menu item |
| `role_code` | A role that can see it |

Super admin gets no rows here, because it always sees everything. Never edit a script once it has run; add a new one instead.

**Check:** restart the API. Both tables exist and contain the menu, and `flyway_schema_history` lists both scripts as successful.

### Step 8: Add sign-in checks and the two endpoints

**Why:** hiding a menu item in the browser is not security. The API must check every request itself.

**Do:**

1. Allow only `/actuator/health` and the API documentation without a token. Everything else needs a valid one.
2. Read the roles from the token's `realm_access.roles` and convert them to Spring Security roles.
3. Write one class that answers "is this user a super admin?". Every later permission check calls it first. It moves to a shared library in Phase 3, when a second service needs it.
4. Add the endpoints:

| Endpoint | Returns |
|---|---|
| `GET /api/platform/me` | Name, username and roles of the signed-in user |
| `GET /api/platform/menu` | The menu tree that user can see |

Example menu response:

```json
[
  {
    "code": "core-hr",
    "label": "Core HR",
    "icon": "users",
    "route": "/core-hr",
    "remoteName": null,
    "availableInPhase": 3,
    "children": [
      {
        "code": "employee-records",
        "label": "Employee Records",
        "icon": "id-card",
        "route": "/core-hr/employee-records",
        "remoteName": "employee-records",
        "availableInPhase": 3,
        "children": []
      }
    ]
  }
]
```

Return errors in the standard problem details format (RFC 9457), which Spring supports. All five services should use it.

**Check:** calling `/api/platform/me` without a token returns 401. Step 15 tests each role with real tokens.

### Step 9: Add the API gateway

**Why:** the web app should know one address, not five. New services can then be added or moved without changing the web app.

**Do:** create a second project in `services/gateway` with the same options as Step 6, but with only the **Gateway** and **Actuator** dependencies. Configure it to:

- run on port 8080
- send `/api/platform/**` and `/api/admin/**` to `http://localhost:8081`
- accept browser calls only from `http://localhost:4200`
- pass the sign-in token through unchanged

The gateway only routes. Each API still checks the token itself, so bypassing the gateway gains nothing.

**Check:** `http://localhost:8080/api/platform/me` returns 401. That shows the request reached the Platform API and was refused for having no token.

## Part D: Web app

### Step 10: Create the Angular workspace

**Why:** a single workspace lets the sub module UIs share one set of library versions while still being built and deployed separately. Mismatched versions are the most common cause of trouble when loading separate UIs together.

**Do:** from the main folder:

```powershell
npx @angular/cli@22 new ui --create-application=false --skip-git
```

Then from `ui`:

```powershell
npx ng generate application hrms-platform --style=scss --routing --ssr=false
```

```powershell
npx ng generate application employee-records --style=scss --routing --ssr=false
```

```powershell
npx ng generate library shared-ui
```

```powershell
npm install primeng @primeuix/themes primeicons @angular/cdk angular-auth-oidc-client
```

**Check:** `npx ng build hrms-platform` finishes without errors.

### Step 11: Add PrimeNG and the licence key

**Why:** setting up the theme once in HRMS Platform gives every sub module the same look.

**Do:**

1. Create `ui/projects/hrms-platform/public/config.example.json` with the API address, the Keycloak address and an empty `primengLicense`.
2. Copy it to `config.local.json` and add your PrimeNG key. Git ignores this file.
3. Load the file before Angular starts, so its values are ready for the app's configuration.
4. Register PrimeNG in HRMS Platform only:

```ts
providePrimeNG({
  license: config.primengLicense,
  theme: { preset: Aura }
})
```

Sub modules use PrimeNG components but never call `providePrimeNG` themselves.

**Check:** a PrimeNG button on a test page has the Aura style, and there is no red "Invalid PrimeUI License" label.

### Step 12: Add sign-in to the web app

**Why:** the layout, menu and every API call depend on knowing who the user is.

**Do:**

1. Configure `angular-auth-oidc-client`:

| Setting | Value |
|---|---|
| Authority | `http://localhost:8180/realms/worknexa` |
| Client | `worknexa-web` |
| Response type | `code` |
| Scope | `openid profile email` |
| Token renewal | Silent renew with refresh tokens |
| Token sent to | `http://localhost:8080` only |

2. Send anyone who is not signed in to Keycloak.
3. After sign-in, call `/api/platform/me`. Send candidates to `/careers` and everyone else to `/dashboard`.
4. Add sign-out to the user menu. It must end the Keycloak session too, not only the app's.

**Check:** you can sign in as `employee`, refresh the page and stay signed in. After signing out, signing in asks for the password again.

### Step 13: Build the layout

**Why:** this is the frame every later page sits in. Getting it right now avoids changing twelve sub modules later.

**Do:** build these parts in `hrms-platform`:

| Part | Behaviour |
|---|---|
| Header | Logo, inactive search, inactive notification bell, user menu with My account and Sign out |
| Main sidebar | Items from `/api/platform/menu`, in order |
| Module sidebar | Replaces the main sidebar inside a main module, with **Back to Main Module** at the top |
| Dynamic container | Shows the page for the current address |
| Footer | Links, policies, copyright |
| Coming soon page | Shown for any menu item without a UI yet, naming its phase |

- **Addresses decide the sidebar.** `/dashboard` shows the main sidebar and `/core-hr/...` shows the Core HR sidebar. Refreshing or sharing a link then always works.
- **Address pattern:** `/main-module/sub-module/page`, for example `/core-hr/employee-records/directory`.
- **Small screens:** the sidebar becomes a menu that slides in.
- **Page tabs** go in `shared-ui` as one component. Each sub module gives it a list of tab names and addresses.
- **Unknown or forbidden addresses** show a "not found" or "no access" page inside the layout.

**Check:** sign in as the super admin and open every main module. The sidebar switches, Back to Main Module returns, and refreshing keeps you on the same page.

### Step 14: Load Employee Records into the container

**Why:** this proves the most uncertain idea in the design: a separately built sub module appearing inside the layout. If it does not work, it is better to know now than in Phase 3.

**Do:** from `ui`:

```powershell
npm install --save-dev @angular-architects/native-federation
```

```powershell
npx ng generate @angular-architects/native-federation:init --project employee-records --port 4201 --type remote
```

```powershell
npx ng generate @angular-architects/native-federation:init --project hrms-platform --port 4200 --type dynamic-host
```

Then:

1. In `employee-records`, expose its routes as `./routes` in `federation.config.mjs`.
2. Give it seven placeholder pages, using the shared tabs: Employee Directory, Employees, My Profile, Change Requests, Documents, Job History and Organisation Chart.
3. In `hrms-platform`, list the address of `employee-records` in `federation.manifest.json`.
4. When a menu item has a `remoteName`, load that UI's routes with the `loadRemoteModule` function returned by `initFederation`. The version imported directly from the package still works but is deprecated.
5. If a sub module cannot be loaded, show a message with a Try again button. The rest of the layout must keep working.

**Check:**

- With both apps running, Core HR > Employee Records shows the seven tabs inside the layout.
- With `employee-records` stopped, the message appears and the other menu items still work.
- The browser's network list shows Angular loaded once, not once per app.

## Part E: Finish

### Step 15: Add the Playwright checks

**Why:** every later phase changes this foundation. These checks show straight away if something that used to work has broken.

**Do:** set up Playwright in `e2e`, reading the test password from an environment variable. Cover these cases:

| # | Check | Expected |
|---|---|---|
| 1 | Open the app while signed out | Login page appears |
| 2 | Sign in with a wrong password | Refused, with a message |
| 3 | Sign in as HR admin | Full menu, without Overall Settings |
| 4 | Sign in as manager, then employee | Menu matches "Menu by role" |
| 5 | Sign in as candidate | Careers placeholder, no sidebar |
| 6 | Open Core HR, then go back | Sidebar switches both ways |
| 7 | Open Employee Records and change tabs | Address and page change, layout stays |
| 8 | Refresh on an inner page | Same page appears |
| 9 | Employee opens the Overall Settings address directly | "No access" page |
| 10 | Call the API without a token | 401 |
| 11 | Get the menu from the API as each test user | Only that role's items |
| 12 | Employee Records UI is unavailable | Message appears, layout keeps working |
| 13 | Sign out | Signing in again needs the password |

Check the super admin by hand, because that account uses an authenticator code and has no stored password.

**Check:** `npx playwright test` passes twice in a row.

### Step 16: Write the README and commit

**Why:** months from now, or for someone viewing the portfolio, the project should start without guesswork.

**Do:**

1. Write `README.md` with what WorkNexa is, the tools needed, the start order, and links to these documents.
2. Give the start order: Docker, Platform API, gateway, Employee Records UI, HRMS Platform UI.
3. Correct anything in this document that turned out differently.
4. Commit. Smaller commits after each step are better still.

**Check:** follow the README from a fresh copy of the repository. The app starts, and no password or key is in Git.

## Phase 1 is done when

- [ ] All five roles can sign in and out
- [ ] Each role sees only its own menu, and the API enforces it
- [ ] The sidebar switches between the main menu and module menus
- [ ] Employee Records loads into the container as a separate app
- [ ] The layout still works when a sub module is unavailable
- [ ] All Playwright checks pass
- [ ] The project starts from a fresh copy using only the README
- [ ] No secrets are in Git

## Risks in this phase

| Risk | What to do |
|---|---|
| Loading separate UIs causes version conflicts | One workspace and one set of versions. Do Step 14 before polishing the layout |
| Not enough memory | Keep Kafka off, and stop UIs that are not being worked on |
| Tokens refused because of the wrong address | Use `http://localhost:8180` everywhere, never `127.0.0.1` or a Docker name |
| Keycloak changes are lost | Update the realm file whenever a setting is changed in the admin console |
