# 🎉 College TechFest Website

```{=html}
<p align="center">
```
`<b>`{=html}A one-stop digital platform for our college's annual
technical fest`</b>`{=html}`<br>`{=html} Discover events · Register ·
Compete · Connect
```{=html}
</p>
```
```{=html}
<p align="center">
```
`<img src="https://img.shields.io/badge/Project-Team%20Project-blue?style=for-the-badge" alt="Team project">`{=html}
`<img src="https://img.shields.io/badge/Status-In%20Development-orange?style=for-the-badge" alt="In development">`{=html}
`<img src="https://img.shields.io/badge/Contributions-Welcome-brightgreen?style=for-the-badge" alt="Contributions welcome">`{=html}
```{=html}
</p>
```
> **Repository:** `college-techfest-website`\
> **Description:** Team project for planning and building the college
> fest website.

------------------------------------------------------------------------

## 📌 Table of Contents

-   [1. Project Overview](#-1-project-overview)
-   [2. Project Objectives](#-2-project-objectives)
-   [3. Scope and Features](#-3-scope-and-features)
-   [4. User Roles](#-4-user-roles)
-   [5. Suggested Technology Stack](#-5-suggested-technology-stack)
-   [6. Website Pages](#-6-website-pages)
-   [7. Project Activities and Work
    Plan](#-7-project-activities-and-work-plan)
-   [8. Suggested Repository
    Structure](#-8-suggested-repository-structure)
-   [9. Database Schema](#-9-database-schema)
-   [10. Main User Workflows](#-10-main-user-workflows)
-   [11. API Planning](#-11-api-planning)
-   [12. Team Roles and
    Responsibilities](#-12-team-roles-and-responsibilities)
-   [13. Git and Collaboration
    Workflow](#-13-git-and-collaboration-workflow)
-   [14. Testing and Quality
    Checklist](#-14-testing-and-quality-checklist)
-   [15. Security and Deployment](#-15-security-and-deployment)
-   [16. Deliverables](#-16-deliverables)
-   [17. Future Enhancements](#-17-future-enhancements)
-   [18. Getting Started](#-18-getting-started)
-   [19. Contribution Guidelines](#-19-contribution-guidelines)

------------------------------------------------------------------------

## 🚀 1. Project Overview

The **College TechFest Website** is a responsive web application
designed to make the planning, promotion, and management of a college
technical festival easier. It will provide students with a central place
to explore events, view schedules, register individually or as teams,
and receive important announcements.

The platform will also provide organizers with an administration area to
manage events, registrations, participants, schedules, and
announcements.

This repository will contain the source code, database design, project
documentation, and other resources developed by the team.

## 🎯 2. Project Objectives

-   Create an attractive, accessible, mobile-friendly fest website.
-   Publish event descriptions, rules, dates, venues, and schedules.
-   Allow students to register for events online.
-   Support individual and team registrations.
-   Give organizers tools to manage events and registrations.
-   Share announcements and important updates.
-   Reduce manual registration and record-keeping.
-   Maintain reliable, secure, and organized participant data.

## ✨ 3. Scope and Features

### Public-facing features

  -----------------------------------------------------------------------
  Feature                 Description             Priority
  ----------------------- ----------------------- -----------------------
  Home page               Fest introduction, hero Must have
                          section, highlights and 
                          calls to action         

  About page              Fest theme, objectives, Must have
                          organizers and college  
                          information             

  Events listing          Browse events by        Must have
                          category, date or type  

  Event details           Rules, eligibility,     Must have
                          team size, venue, date  
                          and prizes              

  Registration            Submit participant and  Must have
                          team details            

  Schedule                View event timings and  Must have
                          locations               

  Announcements           Display notices and     Should have
                          last-minute updates     

  Contact page            Contact details, FAQs   Should have
                          and venue information   

  Responsive design       Support mobile, tablet  Must have
                          and desktop screens     
  -----------------------------------------------------------------------

### Organizer/admin features

-   Secure admin login and role-based access.
-   Create, edit, publish, unpublish and delete events.
-   View, search, filter and export registrations.
-   Manage participants and team details.
-   Update event schedules and venues.
-   Publish and manage announcements.
-   Set registration deadlines and capacity limits.
-   View basic dashboard statistics.

### Optional enhancements

-   Email confirmations and reminders.
-   QR-code check-in at event venues.
-   Payment integration if events have paid entry.
-   Certificates and result publication.
-   Participant dashboard and registration cancellation.
-   Waitlists for events that reach capacity.

**MVP recommendation:** Complete the home page, event listing/details,
registration, admin event management and registration management first.
Add optional features only after the core workflow is stable.

## 👥 4. User Roles

  -----------------------------------------------------------------------
  Role                                Permissions
  ----------------------------------- -----------------------------------
  Visitor                             View public pages, events, schedule
                                      and announcements

  Participant                         Register for events and view their
                                      registration details

  Organizer                           View assigned event registrations
                                      and help manage event operations

  Admin                               Manage users, events,
                                      registrations, schedules and
                                      announcements
  -----------------------------------------------------------------------

Access must be enforced on the server/API, not only by hiding buttons in
the frontend.

## 🧰 5. Suggested Technology Stack

The exact stack can be finalized by the team before implementation. One
practical option is:

  -----------------------------------------------------------------------
  Layer                   Suggested technology    Purpose
  ----------------------- ----------------------- -----------------------
  Frontend                React + Vite            Build reusable UI
                                                  components

  Styling                 CSS / Tailwind CSS      Responsive layouts and
                                                  visual design

  Backend                 Node.js + Express       API and application
                                                  logic

  Database                MySQL                   Store users, events and
                                                  registrations

  Authentication          Session or JWT-based    Secure sign-in
                          authentication          

  Version control         Git + GitHub            Collaboration and
                                                  change tracking

  Deployment              Vercel (frontend) +     Host the application
                          Render/Railway (API)    
  -----------------------------------------------------------------------

Alternative stacks are acceptable. If the team chooses a different
framework or database, update this section and the folder structure to
match the actual implementation.

## 🖥️ 6. Website Pages

  -----------------------------------------------------------------------
  Page                                Main content / components
  ----------------------------------- -----------------------------------
  Home                                Navbar, hero banner, countdown,
                                      featured events, sponsors, footer

  About                               Fest introduction, theme,
                                      objectives and organizing team

  Events                              Search, category filters and event
                                      cards

  Event Details                       Description, rules, eligibility,
                                      team size, date, venue and
                                      registration CTA

  Registration                        Participant form, team details and
                                      confirmation

  Schedule                            Day-wise timetable and venue
                                      details

  Announcements                       Notices, updates and deadlines

  Contact                             Contact form, organizer details,
                                      FAQs and location

  Login                               Participant/admin authentication

  Admin Dashboard                     Statistics, event management and
                                      registration management

  404                                 Friendly page for invalid routes
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## 🗓️ 7. Project Activities and Work Plan

Use the following phases as the team's project plan. Assign an owner and
target date to every task in the team's project tracker.

### Phase 1 --- Initiation and requirement gathering

-   [ ] Agree on the fest website's purpose and target users.
-   [ ] Identify stakeholders: faculty coordinator, fest committee,
    event leads and participants.
-   [ ] Collect event names, categories, rules, dates, venues and
    contact details.
-   [ ] Decide which features belong in the MVP.
-   [ ] Record functional and non-functional requirements.
-   [ ] Define project scope, assumptions, constraints and success
    criteria.
-   [ ] Assign team members and responsibilities.

**Deliverables:** Project brief, requirement list, scope statement and
initial task board.

### Phase 2 --- Planning and design

-   [ ] Prepare a sitemap and page-wise content outline.
-   [ ] Draw user flows for browsing, registration and admin operations.
-   [ ] Create low-fidelity wireframes.
-   [ ] Design the color palette, typography, buttons, cards and spacing
    system.
-   [ ] Create high-fidelity desktop and mobile mockups.
-   [ ] Review designs with the team/coordinator and incorporate
    feedback.
-   [ ] Finalize the technology stack and database design.

**Deliverables:** Sitemap, wireframes, approved UI design and database
ER diagram.

### Phase 3 --- Repository and development setup

-   [ ] Create the GitHub repository and add team members.
-   [ ] Create the agreed folder structure.
-   [ ] Add README, `.gitignore` and environment variable example file.
-   [ ] Configure frontend and backend projects.
-   [ ] Connect the backend to the database.
-   [ ] Add linting/formatting and a basic development script.
-   [ ] Create development branches and agree on pull-request rules.

**Deliverables:** Working local development environment and repository
conventions.

### Phase 4 --- Frontend development

-   [ ] Build the shared navbar, footer and layout.
-   [ ] Develop the home page and hero section.
-   [ ] Build the about page.
-   [ ] Create reusable event cards and category filters.
-   [ ] Build event listing and event detail pages.
-   [ ] Build registration forms with client-side validation.
-   [ ] Develop schedule, announcements and contact pages.
-   [ ] Build login and admin dashboard screens.
-   [ ] Make every page responsive and keyboard accessible.
-   [ ] Add loading, empty, success and error states.

**Deliverables:** Responsive frontend integrated with API endpoints as
they become available.

### Phase 5 --- Backend and database development

-   [ ] Create the database and apply schema migrations.
-   [ ] Implement authentication and authorization.
-   [ ] Create event CRUD APIs.
-   [ ] Create participant and team registration APIs.
-   [ ] Add validation and duplicate-registration checks.
-   [ ] Implement registration capacity and deadline rules.
-   [ ] Create schedule and announcement APIs.
-   [ ] Implement admin reporting and CSV export if required.
-   [ ] Add centralized error handling and request logging.
-   [ ] Keep secrets and credentials in environment variables.

**Deliverables:** Tested backend APIs and database.

### Phase 6 --- Integration

-   [ ] Connect frontend forms to backend APIs.
-   [ ] Display events and schedules using database data.
-   [ ] Connect admin actions to event and registration APIs.
-   [ ] Verify loading and error handling.
-   [ ] Test the complete participant registration journey.
-   [ ] Test the complete admin management journey.
-   [ ] Resolve integration and data consistency issues.

**Deliverables:** End-to-end working application.

### Phase 7 --- Testing and quality assurance

-   [ ] Test all navigation links and page routes.
-   [ ] Test valid, invalid and incomplete form submissions.
-   [ ] Test duplicate and capacity-limited registrations.
-   [ ] Test participant, organizer and admin permissions.
-   [ ] Test on mobile, tablet and desktop.
-   [ ] Test supported browsers.
-   [ ] Check accessibility, contrast, labels and keyboard navigation.
-   [ ] Check API validation, error responses and database constraints.
-   [ ] Fix defects and retest affected features.
-   [ ] Conduct user acceptance testing with sample users.

**Deliverables:** Test cases, defect log and release sign-off.

### Phase 8 --- Deployment and launch

-   [ ] Prepare production environment variables and database.
-   [ ] Deploy the backend and frontend.
-   [ ] Configure production database migrations.
-   [ ] Configure HTTPS and allowed frontend origins.
-   [ ] Test production registration and admin workflows.
-   [ ] Add initial event, schedule and announcement data.
-   [ ] Verify backups and recovery approach.
-   [ ] Share the live URL with stakeholders.
-   [ ] Monitor errors and fix launch issues.

**Deliverables:** Live website, deployment notes and handover
documentation.

### Phase 9 --- Maintenance and project closure

-   [ ] Update event information as organizers provide changes.
-   [ ] Monitor registrations and capacity.
-   [ ] Publish announcements and schedule updates.
-   [ ] Resolve bugs reported by users.
-   [ ] Archive project documentation and final deliverables.
-   [ ] Conduct a team retrospective and record lessons learned.

**Deliverables:** Maintained website, final report and project closure
notes.

### Suggested milestone plan

  -----------------------------------------------------------------------
  Milestone                           Completion criteria
  ----------------------------------- -----------------------------------
  M1: Requirements approved           Scope and MVP agreed

  M2: Design approved                 Sitemap and UI mockups reviewed

  M3: Setup complete                  Frontend, backend and database run
                                      locally

  M4: Core features complete          Events and registration work

  M5: Admin features complete         Events and registrations can be
                                      managed

  M6: Integration complete            Main user journeys work end to end

  M7: Testing complete                Critical defects resolved

  M8: Launch                          Production website verified
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## 📁 8. Suggested Repository Structure

The following is a suggested structure for a React + Node.js + Express +
MySQL implementation. Adjust it to the stack the team actually adopts.

``` text
college-techfest-website/
│
├── client/                         # Frontend application
│   ├── public/
│   │   ├── images/
│   │   ├── icons/
│   │   └── favicon.ico
│   │
│   ├── src/
│   │   ├── assets/                  # Images, fonts and static assets
│   │   ├── components/              # Reusable UI components
│   │   │   ├── Navbar.jsx
│   │   │   ├── Footer.jsx
│   │   │   ├── EventCard.jsx
│   │   │   ├── Button.jsx
│   │   │   └── ProtectedRoute.jsx
│   │   │
│   │   ├── pages/                   # Route-level pages
│   │   │   ├── Home.jsx
│   │   │   ├── About.jsx
│   │   │   ├── Events.jsx
│   │   │   ├── EventDetails.jsx
│   │   │   ├── Register.jsx
│   │   │   ├── Schedule.jsx
│   │   │   ├── Announcements.jsx
│   │   │   ├── Contact.jsx
│   │   │   ├── Login.jsx
│   │   │   └── admin/
│   │   │       ├── Dashboard.jsx
│   │   │       ├── ManageEvents.jsx
│   │   │       └── ManageRegistrations.jsx
│   │   │
│   │   ├── services/                # API calls
│   │   ├── hooks/                   # Custom React hooks
│   │   ├── context/                 # Shared application state
│   │   ├── utils/                   # Helpers and validators
│   │   ├── styles/                  # Global and component styles
│   │   ├── App.jsx
│   │   └── main.jsx
│   │
│   ├── .env.example
│   └── package.json
│
├── server/                         # Backend application
│   ├── src/
│   │   ├── config/                  # Database and app configuration
│   │   ├── controllers/             # Request handlers
│   │   ├── middleware/              # Authentication, roles and errors
│   │   ├── models/                  # Database models/queries
│   │   ├── routes/                  # API route definitions
│   │   ├── services/                # Business logic
│   │   ├── validators/              # Request validation schemas
│   │   ├── utils/
│   │   ├── app.js
│   │   └── server.js
│   │
│   ├── migrations/                  # Version-controlled schema changes
│   ├── seeds/                       # Development/sample data
│   ├── tests/
│   ├── .env.example
│   └── package.json
│
├── database/
│   ├── schema.sql                   # Initial database schema
│   ├── seed.sql                     # Optional sample records
│   └── er-diagram.png               # Database ER diagram
│
├── docs/
│   ├── requirements.md
│   ├── project-plan.md
│   ├── user-flows.md
│   ├── api-documentation.md
│   ├── test-cases.md
│   └── screenshots/
│
├── .github/
│   └── pull_request_template.md
│
├── .gitignore
├── LICENSE
└── README.md
```

### Folder responsibilities

-   `client/`: All frontend pages, components, styling and API
    integration.
-   `server/`: API routes, business logic, authentication and database
    access.
-   `database/`: SQL schema, seed data and ER diagram.
-   `docs/`: Requirements, planning, API documentation and test
    evidence.
-   `.github/`: Contribution templates and repository collaboration
    settings.

------------------------------------------------------------------------

## 🗄️ 9. Database Schema

This is a proposed relational schema for the MVP using **MySQL**. It is
a starting design; confirm the final fields and rules with the fest
committee before implementation.

### Entity relationship overview

``` mermaid
erDiagram
    USERS ||--o{ REGISTRATIONS : submits
    EVENTS ||--o{ REGISTRATIONS : receives
    REGISTRATIONS ||--o{ REGISTRATION_MEMBERS : contains
    USERS o|--o{ REGISTRATION_MEMBERS : participates
    EVENTS ||--o{ EVENT_SCHEDULE : has
    USERS ||--o{ ANNOUNCEMENTS : creates

    USERS {
        int user_id PK
        varchar name
        varchar email UK
        varchar password_hash
        enum role
        datetime created_at
    }

    EVENTS {
        int event_id PK
        varchar title
        text description
        varchar category
        datetime start_time
        datetime end_time
        varchar venue
        int max_participants
        int max_team_size
        enum registration_type
        enum status
    }

    REGISTRATIONS {
        int registration_id PK
        int user_id FK
        int event_id FK
        varchar team_name
        enum status
        datetime registered_at
    }

    REGISTRATION_MEMBERS {
        int member_id PK
        int registration_id FK
        int user_id FK
        varchar member_name
        varchar member_email
    }

    EVENT_SCHEDULE {
        int schedule_id PK
        int event_id FK
        datetime start_time
        datetime end_time
        varchar venue
        text notes
    }

    ANNOUNCEMENTS {
        int announcement_id PK
        int created_by FK
        varchar title
        text message
        datetime published_at
        enum status
    }
```

### Table descriptions

#### 1. `users`

Stores participant, organizer and admin accounts.

  -----------------------------------------------------------------------
  Column                  Type                    Constraints / purpose
  ----------------------- ----------------------- -----------------------
  `user_id`               INT                     Primary key, auto
                                                  increment

  `name`                  VARCHAR(100)            Required full name

  `email`                 VARCHAR(150)            Required, unique

  `password_hash`         VARCHAR(255)            Store a password hash,
                                                  never plain text

  `phone`                 VARCHAR(20)             Optional contact number

  `college_name`          VARCHAR(150)            Optional institution

  `role`                  ENUM                    `participant`,
                                                  `organizer`, `admin`

  `created_at`            DATETIME                Account creation time
  -----------------------------------------------------------------------

#### 2. `events`

Stores all fest events and registration rules.

  Column                    Type           Constraints / purpose
  ------------------------- -------------- ------------------------------------------------
  `event_id`                INT            Primary key
  `title`                   VARCHAR(150)   Event name
  `description`             TEXT           Event overview
  `category`                VARCHAR(80)    Coding, robotics, quiz, etc.
  `rules`                   TEXT           Participation rules
  `start_time`              DATETIME       Event start
  `end_time`                DATETIME       Event end
  `venue`                   VARCHAR(150)   Event location
  `max_participants`        INT            Optional registration capacity
  `min_team_size`           INT            Minimum team size
  `max_team_size`           INT            Maximum team size
  `registration_type`       ENUM           `individual` or `team`
  `registration_deadline`   DATETIME       Last date/time to register
  `status`                  ENUM           `draft`, `published`, `cancelled`, `completed`
  `created_at`              DATETIME       Record creation time

#### 3. `registrations`

Represents one registration entry for an event. For a team event, one
registration represents the team.

  -----------------------------------------------------------------------
  Column                  Type                    Constraints / purpose
  ----------------------- ----------------------- -----------------------
  `registration_id`       INT                     Primary key

  `user_id`               INT                     Foreign key to `users`;
                                                  registering user/team
                                                  leader

  `event_id`              INT                     Foreign key to `events`

  `team_name`             VARCHAR(120)            Nullable for individual
                                                  events

  `status`                ENUM                    `pending`, `confirmed`,
                                                  `cancelled`,
                                                  `waitlisted`

  `registered_at`         DATETIME                Registration timestamp
  -----------------------------------------------------------------------

Add a unique constraint on `(user_id, event_id)` if each user may create
only one registration per event. If team membership rules differ,
enforce duplicate prevention using the agreed business rule.

#### 4. `registration_members`

Stores the members belonging to a registration/team.

  Column              Type           Constraints / purpose
  ------------------- -------------- -----------------------------------------------
  `member_id`         INT            Primary key
  `registration_id`   INT            Foreign key to `registrations`
  `user_id`           INT            Nullable foreign key if member has an account
  `member_name`       VARCHAR(100)   Required participant name
  `member_email`      VARCHAR(150)   Required participant email

Use a uniqueness rule for `(registration_id, member_email)` to prevent
adding the same email twice to one team.

#### 5. `event_schedule`

Stores schedule entries and venue information. A separate table allows
an event to have multiple schedule slots if needed.

  Column          Type           Constraints / purpose
  --------------- -------------- -------------------------
  `schedule_id`   INT            Primary key
  `event_id`      INT            Foreign key to `events`
  `start_time`    DATETIME       Slot start
  `end_time`      DATETIME       Slot end
  `venue`         VARCHAR(150)   Slot location
  `notes`         TEXT           Optional instructions

#### 6. `announcements`

Stores notices published by admins or authorized organizers.

  Column              Type           Constraints / purpose
  ------------------- -------------- ----------------------------------
  `announcement_id`   INT            Primary key
  `created_by`        INT            Foreign key to `users`
  `title`             VARCHAR(150)   Announcement heading
  `message`           TEXT           Announcement content
  `published_at`      DATETIME       Publication time
  `status`            ENUM           `draft`, `published`, `archived`

### Important database rules

-   Use primary keys and foreign keys to preserve referential integrity.
-   Make account email addresses unique.
-   Hash passwords using a suitable password-hashing algorithm such as
    Argon2id or bcrypt.
-   Validate event deadlines, capacity and team-size limits on the
    server.
-   Use transactions when creating a registration and its team members.
-   Prevent duplicate registrations according to the fest's rules.
-   Add indexes to commonly filtered columns such as `events.status`,
    `events.category`, `events.start_time`, and
    `registrations.event_id`.
-   Store timestamps consistently; decide on the application's timezone
    and display times clearly.
-   Consider adding `updated_at`, audit logs, payment tables or check-in
    tables if those features enter the scope.

### Example SQL schema

The SQL below is a starter schema, not a substitute for migrations and
application-level validation.

``` sql
CREATE DATABASE college_techfest;
USE college_techfest;

CREATE TABLE users (
    user_id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(150) NOT NULL UNIQUE,
    password_hash VARCHAR(255) NOT NULL,
    phone VARCHAR(20),
    college_name VARCHAR(150),
    role ENUM('participant', 'organizer', 'admin')
        NOT NULL DEFAULT 'participant',
    created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE events (
    event_id INT AUTO_INCREMENT PRIMARY KEY,
    title VARCHAR(150) NOT NULL,
    description TEXT,
    category VARCHAR(80),
    rules TEXT,
    start_time DATETIME NOT NULL,
    end_time DATETIME NOT NULL,
    venue VARCHAR(150),
    max_participants INT,
    min_team_size INT NOT NULL DEFAULT 1,
    max_team_size INT NOT NULL DEFAULT 1,
    registration_type ENUM('individual', 'team')
        NOT NULL DEFAULT 'individual',
    registration_deadline DATETIME,
    status ENUM('draft', 'published', 'cancelled', 'completed')
        NOT NULL DEFAULT 'draft',
    created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE registrations (
    registration_id INT AUTO_INCREMENT PRIMARY KEY,
    user_id INT NOT NULL,
    event_id INT NOT NULL,
    team_name VARCHAR(120),
    status ENUM('pending', 'confirmed', 'cancelled', 'waitlisted')
        NOT NULL DEFAULT 'confirmed',
    registered_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    CONSTRAINT fk_registration_user
        FOREIGN KEY (user_id) REFERENCES users(user_id),
    CONSTRAINT fk_registration_event
        FOREIGN KEY (event_id) REFERENCES events(event_id),
    CONSTRAINT uq_user_event UNIQUE (user_id, event_id)
);

CREATE TABLE registration_members (
    member_id INT AUTO_INCREMENT PRIMARY KEY,
    registration_id INT NOT NULL,
    user_id INT NULL,
    member_name VARCHAR(100) NOT NULL,
    member_email VARCHAR(150) NOT NULL,
    CONSTRAINT fk_member_registration
        FOREIGN KEY (registration_id)
        REFERENCES registrations(registration_id)
        ON DELETE CASCADE,
    CONSTRAINT fk_member_user
        FOREIGN KEY (user_id) REFERENCES users(user_id),
    CONSTRAINT uq_registration_member_email
        UNIQUE (registration_id, member_email)
);

CREATE TABLE event_schedule (
    schedule_id INT AUTO_INCREMENT PRIMARY KEY,
    event_id INT NOT NULL,
    start_time DATETIME NOT NULL,
    end_time DATETIME NOT NULL,
    venue VARCHAR(150),
    notes TEXT,
    CONSTRAINT fk_schedule_event
        FOREIGN KEY (event_id) REFERENCES events(event_id)
        ON DELETE CASCADE
);

CREATE TABLE announcements (
    announcement_id INT AUTO_INCREMENT PRIMARY KEY,
    created_by INT NOT NULL,
    title VARCHAR(150) NOT NULL,
    message TEXT NOT NULL,
    published_at DATETIME,
    status ENUM('draft', 'published', 'archived')
        NOT NULL DEFAULT 'draft',
    CONSTRAINT fk_announcement_creator
        FOREIGN KEY (created_by) REFERENCES users(user_id)
);

CREATE INDEX idx_events_status ON events(status);
CREATE INDEX idx_events_category ON events(category);
CREATE INDEX idx_events_start_time ON events(start_time);
CREATE INDEX idx_registrations_event ON registrations(event_id);
```

------------------------------------------------------------------------

## 🔄 10. Main User Workflows

### Participant registration flow

1.  Visitor opens the website.
2.  Visitor browses the event list.
3.  Visitor opens an event's detail page.
4.  Visitor checks eligibility, rules, deadline and team size.
5.  Visitor signs in or creates an account if required.
6.  Visitor fills in the registration form and team-member details.
7.  Backend validates the request and checks event capacity/deadline.
8.  Registration and member records are saved in a database transaction.
9.  Website displays a confirmation message and registration reference.
10. Participant can view their registration status.

### Admin event-management flow

1.  Admin signs in.
2.  Admin opens the dashboard.
3.  Admin creates an event and enters its details.
4.  Admin saves it as a draft and reviews the information.
5.  Admin publishes the event.
6.  Admin updates event information when required.
7.  Admin monitors registrations and exports records if needed.
8.  Admin marks the event completed or cancelled when appropriate.

### Announcement flow

1.  Authorized organizer/admin signs in.
2.  They create an announcement.
3.  They preview and publish it.
4.  The announcement appears on the public website.
5.  They can archive or update it later.

------------------------------------------------------------------------

## 🔌 11. API Planning

Suggested REST API routes for the proposed Express backend:

  -----------------------------------------------------------------------------------
  Method            Endpoint                     Purpose           Access
  ----------------- ---------------------------- ----------------- ------------------
  `POST`            `/api/auth/register`         Create account    Public

  `POST`            `/api/auth/login`            Sign in           Public

  `POST`            `/api/auth/logout`           Sign out          Authenticated

  `GET`             `/api/events`                List published    Public
                                                 events            

  `GET`             `/api/events/:id`            Get event details Public

  `POST`            `/api/events`                Create event      Admin/authorized
                                                                   organizer

  `PUT`             `/api/events/:id`            Update event      Admin/authorized
                                                                   organizer

  `DELETE`          `/api/events/:id`            Delete/archive    Admin
                                                 event             

  `POST`            `/api/registrations`         Register for an   Participant
                                                 event             

  `GET`             `/api/registrations/me`      View own          Participant
                                                 registrations     

  `GET`             `/api/admin/registrations`   View              Admin/authorized
                                                 registrations     organizer

  `GET`             `/api/schedule`              View schedule     Public

  `POST`            `/api/schedule`              Add schedule      Admin
                                                 entry             

  `GET`             `/api/announcements`         View published    Public
                                                 notices           

  `POST`            `/api/announcements`         Publish notice    Admin/authorized
                                                                   organizer
  -----------------------------------------------------------------------------------

Return consistent HTTP status codes and JSON error messages. Validate
all request bodies and path parameters on the backend.

------------------------------------------------------------------------

## 🧑‍🤝‍🧑 12. Team Roles and Responsibilities

A team can divide the work as follows. One person may take more than one
role depending on team size.

  -----------------------------------------------------------------------
  Role                                Responsibilities
  ----------------------------------- -----------------------------------
  Project Lead                        Track scope, milestones, meetings,
                                      task assignments and risks

  UI/UX Designer                      Sitemap, wireframes, visual design
                                      and usability review

  Frontend Developer                  Pages, reusable components, forms
                                      and API integration

  Backend Developer                   API routes, authentication,
                                      validation and business logic

  Database Developer                  ER diagram, schema, constraints,
                                      indexes and seed data

  QA/Documentation                    Test cases, bug reports, README,
                                      screenshots and user guide

  Deployment Lead                     Hosting, environment configuration,
                                      release checks and monitoring
  -----------------------------------------------------------------------

### Team coordination checklist

-   [ ] Hold a short planning meeting at the start of each work cycle.
-   [ ] Keep tasks in GitHub Issues or a Project board.
-   [ ] Give each task one owner and a clear acceptance criterion.
-   [ ] Share progress and blockers regularly.
-   [ ] Review code before merging pull requests.
-   [ ] Update documentation when features or APIs change.

## 🌿 13. Git and Collaboration Workflow

Use a simple feature-branch workflow:

1.  Keep `main` stable and deployable.
2.  Create a branch for each feature or fix.
3.  Commit small, meaningful changes.
4.  Push the branch and open a pull request.
5.  Ask at least one teammate to review the changes.
6.  Resolve review comments and run relevant tests.
7.  Merge only after checks pass.

### Branch naming examples

``` text
feature/homepage
feature/event-list
feature/registration-api
feature/admin-dashboard
fix/mobile-navbar
docs/update-readme
```

### Commit message examples

``` text
feat: add event listing page
feat: implement participant registration
fix: validate team member emails
docs: add database schema to README
style: improve mobile navigation
test: add registration API tests
```

### Pull request checklist

-   [ ] The change has a clear description.
-   [ ] Related issue/task is linked.
-   [ ] Code follows the agreed style.
-   [ ] No passwords, API keys or `.env` files are committed.
-   [ ] Tests pass and screenshots are attached for UI changes.
-   [ ] Documentation is updated where necessary.

------------------------------------------------------------------------

## 🧪 14. Testing and Quality Checklist

  -----------------------------------------------------------------------
  Area                                Example test
  ----------------------------------- -----------------------------------
  Navigation                          Every menu link opens the correct
                                      page

  Event listing                       Only published events appear
                                      publicly

  Event details                       Correct rules, venue and schedule
                                      are shown

  Registration                        Valid participant can register
                                      successfully

  Validation                          Missing or invalid fields show
                                      useful messages

  Duplicate prevention                A duplicate registration is
                                      rejected

  Capacity                            Registration is blocked or
                                      waitlisted when full

  Team registration                   Team size and duplicate members are
                                      validated

  Authentication                      Invalid credentials are rejected

  Authorization                       Participant cannot access admin
                                      APIs

  Admin                               Authorized admin can create and
                                      update events

  Responsive UI                       Pages work at mobile, tablet and
                                      desktop widths

  Accessibility                       Forms have labels and controls are
                                      keyboard accessible

  Security                            Inputs are validated and secrets
                                      are not exposed
  -----------------------------------------------------------------------

Record bugs with: title, steps to reproduce, expected result, actual
result, severity, owner and status.

## 🔐 15. Security and Deployment

### Security essentials

-   Hash passwords; never store plain-text passwords.
-   Use HTTPS in production.
-   Keep secrets in environment variables and out of Git.
-   Validate and sanitize user input on the server.
-   Use parameterized SQL queries or a safe ORM.
-   Enforce role permissions on protected API endpoints.
-   Apply rate limits to login and other sensitive endpoints.
-   Configure CORS for trusted frontend origins.
-   Avoid exposing stack traces or sensitive information in production
    errors.
-   Collect only participant data that the fest genuinely needs.
-   Restrict access to registration exports and admin functions.

### Environment variable example

Create local `.env` files based on these examples. Do not commit real
credentials.

**`server/.env.example`**

``` env
PORT=5000
NODE_ENV=development
DB_HOST=localhost
DB_PORT=3306
DB_NAME=college_techfest
DB_USER=your_local_db_user
DB_PASSWORD=replace_me
SESSION_SECRET=replace_with_a_long_random_secret
CLIENT_URL=http://localhost:5173
```

**`client/.env.example`**

``` env
VITE_API_BASE_URL=http://localhost:5000/api
```

### Deployment checklist

-   [ ] Production database is provisioned.
-   [ ] Migrations are applied.
-   [ ] Production secrets are configured in the hosting provider.
-   [ ] Frontend and backend URLs are configured correctly.
-   [ ] HTTPS is enabled.
-   [ ] Admin account is created securely.
-   [ ] Test registration is completed successfully.
-   [ ] Database backup and recovery plan is documented.
-   [ ] Logs and error monitoring are available.

------------------------------------------------------------------------

## 📦 16. Deliverables

At project completion, the team should submit:

-   [ ] GitHub repository with organized source code.
-   [ ] Responsive, deployed college fest website.
-   [ ] Project proposal and requirements document.
-   [ ] Sitemap, wireframes and final UI designs.
-   [ ] Database ER diagram and SQL schema.
-   [ ] API documentation.
-   [ ] Test cases and test results.
-   [ ] Admin/organizer usage instructions.
-   [ ] Screenshots of major website pages.
-   [ ] Final project report and presentation.
-   [ ] Deployment URL and handover notes.

## 💡 17. Future Enhancements

After the MVP is stable, the team can consider:

-   QR-code based participant check-in.
-   Automated email/SMS notifications.
-   Online payment and receipt generation.
-   Digital certificates.
-   Live leaderboards and result announcements.
-   Sponsor and partner management.
-   Analytics for registrations and event popularity.
-   Feedback and post-event surveys.
-   Multi-year fest archives.

## ▶️ 18. Getting Started

The exact commands depend on the final stack. For the suggested React +
Vite and Express setup, a typical local workflow is:

### Prerequisites

-   Node.js (LTS version)
-   npm
-   MySQL Server
-   Git

### 1. Clone the repository

``` bash
git clone https://github.com/<your-organization-or-username>/college-techfest-website.git
cd college-techfest-website
```

### 2. Set up the database

Create the database and run the SQL schema:

``` bash
mysql -u your_local_db_user -p < database/schema.sql
```

If your team uses migrations, run the project's migration command
instead.

### 3. Configure environment variables

Copy the example environment files and fill in local values:

``` bash
# Windows PowerShell
Copy-Item server/.env.example server/.env
Copy-Item client/.env.example client/.env
```

Do not share or commit the completed `.env` files.

### 4. Install dependencies

``` bash
cd server
npm install

cd ../client
npm install
```

### 5. Run the applications

Open two terminals.

**Terminal 1 --- Backend**

``` bash
cd server
npm run dev
```

**Terminal 2 --- Frontend**

``` bash
cd client
npm run dev
```

Open the local frontend URL printed by Vite (commonly
`http://localhost:5173`).

> These commands are a setup guide. Add the corresponding scripts to
> each `package.json` and adjust them if the selected stack differs.

------------------------------------------------------------------------

## 🤝 19. Contribution Guidelines

We welcome contributions from all project team members.

1.  Discuss major changes with the team before implementation.
2.  Pick or create a GitHub Issue for the task.
3.  Create a feature branch.
4.  Make focused commits.
5.  Test your changes locally.
6.  Open a pull request with a clear summary and screenshots where
    relevant.
7.  Address review feedback before merging.

### Definition of Done

A task is complete when:

-   Its acceptance criteria are met.
-   The implementation works in the agreed environment.
-   Relevant tests have passed.
-   No known critical issue remains.
-   Documentation is updated where needed.
-   The pull request has been reviewed and merged.

------------------------------------------------------------------------

## 🌟 Project Vision

**One fest. One platform. Countless opportunities.**

Our goal is to build a website that makes the college TechFest easier to
discover, participate in and manage --- while giving the team practical
experience in planning, UI/UX design, frontend and backend development,
database design, testing and deployment.

```{=html}
<p align="center">
```
Made with ❤️ by the College TechFest Team
```{=html}
</p>
```
