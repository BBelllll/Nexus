# NexusPM

**NexusPM** is a modern project management and department dashboard platform designed for the daily worker, department leader, and organization that needs clearer visibility into projects, tasks, automations, and team priorities.

NexusPM is built around a simple idea:

> Project management should feel calm, beautiful, organized, and useful every single day.

Rather than feeling like a spreadsheet with extra buttons, NexusPM is designed to become a full project operating system where teams can track work, manage departments, build dashboards, automate reminders, and create custom workspaces.

---

## Vision

NexusPM is inspired by the question:

**What would project management look like if it were built with the simplicity, polish, and intentionality of an Apple product?**

The goal is not to copy existing tools. The goal is to create the next step in project management for companies and daily workers.

NexusPM brings together:

- Department dashboards
- Project tracking
- Personal task views
- Executive visibility
- Custom workspaces
- Automations
- Activity history
- Role-based access
- Clean, modern design

---

## Core Product Goals

NexusPM is being built to help organizations answer questions like:

- What projects are active right now?
- Which projects are at risk?
- What tasks are assigned to me?
- What is due soon?
- What work is overdue?
- Which departments need support?
- What changed recently?
- What needs leadership attention?
- Can a department build its own custom dashboard without rebuilding the whole system?

---

## Key Features

### 1. Project Tracking

Create and manage projects across departments.

Projects include:

- Project name
- Department
- Owner
- Contributors
- Status
- Priority
- Start date
- Due date
- Percent complete
- Description
- Tags
- Activity history

Supported project statuses:

- Not Started
- In Progress
- At Risk
- On Hold
- Complete
- Archived

---

### 2. Task Management

Each project can include detailed tasks.

Tasks include:

- Task name
- Description
- Owner
- Contributor
- Status
- Priority
- Start date
- Due date
- Percent complete
- Remaining duration
- Notes
- Comments
- Last updated date

Supported task statuses:

- Not Started
- In Progress
- Blocked
- Needs Review
- Complete
- Past Due

---

### 3. My Work

The **My Work** page is a personal command center for each user.

It shows:

- Tasks assigned to the current user
- Projects owned by the current user
- Upcoming due dates
- Past due tasks
- Recently updated work
- Priority items needing attention

This page is designed to help employees start their day with clarity.

---

### 4. Department Dashboards

Departments can have their own dashboards showing:

- Active projects
- At-risk projects
- Completed projects
- Upcoming deadlines
- Department workload
- Recently updated items
- Key performance metrics

Example departments:

- HR
- Benefits
- Compensation
- Talent Acquisition
- Operations
- Finance
- IT
- Labor Relations

---

### 5. Executive Dashboards

Executive dashboards provide higher-level visibility across the organization.

These dashboards are designed to answer:

- What is happening across all departments?
- Which initiatives are behind?
- What needs leadership attention?
- Which teams are overloaded?
- What progress has been made?

---

### 6. Custom Workspaces

NexusPM includes the foundation for a custom workspace builder.

The long-term goal is to allow departments to create their own custom pages and dashboards without needing a developer.

Workspace blocks may include:

- Text blocks
- Metric cards
- Project lists
- Task lists
- Embedded links
- Custom HTML blocks
- Department announcements
- Dashboard widgets

Custom HTML should be handled carefully using sandboxing or sanitization to protect users and company data.

---

### 7. Automations

NexusPM includes the foundation for automation rules.

Example automations:

- Remind an owner when a task is due in 7 days
- Remind an owner when a task is due in 1 day
- Mark tasks as Past Due when the due date passes
- Notify a project owner when a project becomes At Risk
- Send summary updates to department leaders

Future automation integrations may include:

- Email
- Microsoft Teams
- Slack
- Outlook
- SharePoint
- Smartsheet imports
- Calendar reminders

---

### 8. Activity Log

Important changes are tracked in an activity log.

Examples:

- Project created
- Task created
- Status changed
- Owner changed
- Due date changed
- Comment added
- Automation triggered

This creates better visibility and accountability across teams.

---

## Tech Stack

The recommended stack for NexusPM is:

- **Next.js** - Full-stack React framework
- **TypeScript** - Type-safe development
- **Tailwind CSS** - Utility-first styling
- **shadcn/ui** - Modern UI components
- **Supabase** - Authentication, database, storage, and security
- **Postgres** - Relational database
- **TanStack Table** - Advanced table and grid views
- **Recharts** - Dashboard charts
- **Framer Motion** - Smooth UI animations
- **Lucide React** - Icon system
- **Zod** - Schema validation
- **React Hook Form** - Forms

---

## Suggested Folder Structure

```text
nexuspm/
├── app/
│   ├── page.tsx
│   ├── login/
│   ├── signup/
│   └── app/
│       ├── page.tsx
│       ├── my-work/
│       ├── projects/
│       ├── departments/
│       ├── dashboards/
│       ├── workspace-builder/
│       ├── automations/
│       ├── activity/
│       └── settings/
├── components/
│   ├── ui/
│   ├── app-shell/
│   ├── dashboards/
│   ├── projects/
│   ├── tasks/
│   ├── departments/
│   ├── automations/
│   └── workspace-builder/
├── lib/
│   ├── supabase/
│   ├── validations/
│   ├── permissions/
│   └── utils.ts
├── types/
├── styles/
├── supabase/
│   ├── migrations/
│   └── seed.sql
├── public/
├── .env.example
├── README.md
└── package.json
