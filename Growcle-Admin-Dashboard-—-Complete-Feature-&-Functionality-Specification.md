## 1. Purpose

The Admin Dashboard is the highest-level management interface in Growcle.

The Admin represents the Growcle platform owner/founder and is responsible for managing the overall platform structure, chapters, directors, leadership assignments, members, visitors, meetings, referrals, payments, notifications, and platform-level analytics.

The Admin has the broadest access in the system.

The Admin Dashboard must not be treated as a normal chapter dashboard. It is a platform-level control center that allows the Admin to manage and monitor multiple chapters and their users.

---

# 2. Admin Role

## Role Name

`ADMIN`

## Responsibility

The Admin is responsible for:

- Creating and managing chapters
- Assigning Directors
- Managing chapter leadership
- Managing members
- Managing visitors
- Managing meetings
- Monitoring attendance
- Monitoring referrals
- Monitoring one-to-one activity
- Monitoring payments
- Managing notifications
- Managing platform-level settings
- Viewing platform-wide analytics
- Managing roles and permissions where permitted
- Viewing important audit activity

The Admin should be able to move between chapters without being restricted to a single chapter.

---

# 3. Admin Dashboard Route

Recommended route:

`/dashboard/admin`

The Admin dashboard should load the platform-level overview.

It should not automatically open a single chapter unless the Admin explicitly selects one.

---

# 4. Admin Dashboard Layout

The Admin workspace should contain:

- Sidebar
- Top navigation
- Global search
- Organization/chapter selector where required
- Notification center
- User profile menu
- Breadcrumbs
- Main content area

The layout must be responsive.

---

# 5. Admin Sidebar

Recommended navigation:

```text
Dashboard

Chapters
Members
Directors
Leadership
Visitors

Meetings
Attendance

Referrals
One-to-Ones

Payments

Notifications

Reports & Analytics

RBAC

Audit Logs

Platform Settings