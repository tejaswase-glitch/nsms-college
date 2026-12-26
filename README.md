# NSMS – Nursing Student Management System

**Parvatibai School of Nursing, Wardha**

A mobile-first web application for managing ANM student records, attendance, assessments, marks and individual student reports.

## Technology
- HTML, CSS and JavaScript
- Supabase Auth + PostgreSQL + Row Level Security + private Storage
- GitHub repository: https://github.com/tejaswase-glitch/nsms-college
- Planned hosting: Cloudflare Pages

## Database installed
The Supabase project has the initial NSMS schema:
- Academic sessions
- ANM First Year and ANM Second Year classes
- Subjects
- Admin and Teacher profiles
- Teacher-to-class assignments
- Student records and soft archiving
- Daily attendance
- Assessments, assessment subjects and marks
- Teacher remarks and audit log
- Private student photo bucket

All public application tables have Row Level Security enabled. Student photos are stored in a private bucket.

## First-time setup
1. In Supabase Dashboard → Authentication → Users, create the first administrator account.
2. The database trigger automatically creates a profile with the Teacher role.
3. In Supabase SQL Editor, promote that first account to Admin. Replace the email below:
   ```sql
   update public.profiles set role = 'admin' where email = 'YOUR_ADMIN_EMAIL';
   ```
4. Open the deployed NSMS website and sign in with that account.
5. In **Academic Setup**, create the academic session and add subjects for each ANM class.
6. Create teacher accounts in Supabase Authentication → Users → Add user. They receive Teacher role automatically.
7. In **Staff & Access**, set roles and active status. Teacher class assignment management is a remaining setup task in this initial release.

## Deploy to Cloudflare Pages
- Connect this GitHub repository to Cloudflare Pages.
- Framework preset: None.
- Build command: leave blank.
- Build output directory: `/`.
- Deploy the `main` branch.

## Security
- The browser uses only the Supabase publishable key. Never put a secret/service-role key in this repository.
- Student photos use the private `student-photos` bucket.
- Student records are archived rather than permanently deleted.
- Before real student data is entered, complete teacher assignment UI, test with separate Admin and Teacher accounts, and configure backups.

## Release status
**Foundation release.** The database and initial web interface are in place. End-to-end testing, teacher assignment workflow, class-wise exports and production deployment still need to be completed before live college use.
