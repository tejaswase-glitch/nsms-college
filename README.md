# NSMS – Nursing Student Management System

**Parvatibai School of Nursing, Wardha**

A mobile-first web application for ANM student records, attendance, assessments, marks, teacher remarks and printable individual reports.

## Technology
- HTML, CSS and JavaScript
- Supabase Auth, PostgreSQL, Row Level Security and private Storage
- GitHub repository: https://github.com/tejaswase-glitch/nsms-college
- Planned hosting: Cloudflare Pages

## Supabase foundation installed
- Academic sessions
- ANM First Year and ANM Second Year classes
- Subjects and teacher-to-class/session assignments
- Admin and Teacher profiles
- Student records with soft archiving and private student-photo storage
- Daily attendance
- Assessments, subject-wise marks and teacher remarks
- Individual printable student report
- RLS enabled on all public application tables
- Database checks prevent marks exceeding maximum marks and prevent mismatched student/session records

## First-time setup
1. In Supabase Dashboard → Authentication → Users, create the first administrator account.
2. The database trigger automatically creates a profile with the Teacher role.
3. In Supabase SQL Editor, promote that account to Admin. Replace the email:
   ```sql
   update public.profiles set role = 'admin' where email = 'YOUR_ADMIN_EMAIL';
   ```
4. Deploy this repository to Cloudflare Pages (framework preset None, no build command, output directory `/`).
5. Sign in, create the academic session and subjects in Academic Setup.
6. Create teacher accounts in Supabase Authentication → Users → Add user. They receive Teacher role automatically.
7. In Staff & Access, set roles and active status, then assign teachers to their classes, subjects and sessions.

## Security
- The browser uses only the Supabase publishable key. Never put a secret/service-role key in this repository.
- Student photos use the private `student-photos` bucket.
- Student records are archived rather than permanently deleted.
- Before live college use, complete end-to-end testing with separate Admin and Teacher accounts and configure backups.

## Release status
**Initial working release committed.** Database schema, authentication foundation and the initial responsive web interface are in place. Cloudflare Pages deployment and end-to-end user acceptance testing remain before production use.