# NSMS – Nursing Student Management System

**Parvatibai School of Nursing, Wardha**

A mobile-first website for ANM First Year and ANM Second Year student records, attendance, assessments, marks, teacher remarks and printable individual academic reports.

## Services
- Website: GitHub Pages (static frontend only)
- Database, login, permissions and private student photos: Supabase
- Supabase project region: Mumbai (ap-south-1)
- Frontend entry point: `index.html`
- No build step required.

## Deploy / update
A GitHub Actions workflow publishes the repository root to GitHub Pages whenever code is pushed to `main`.

1. Open repository **Settings → Pages**.
2. Under **Build and deployment**, choose **Deploy from a branch** only if the workflow deployment option is unavailable; preferred source is **GitHub Actions**.
3. If GitHub asks for a source, choose **GitHub Actions**.
4. Open the **Actions** tab and wait for **Deploy NSMS to GitHub Pages** to finish.
5. Your website URL will be `https://tejaswase-glitch.github.io/nsms-college/`.

If the workflow reports that Pages is not enabled, complete step 1–3 above and rerun the workflow.

## First administrator setup
1. In Supabase Dashboard → Authentication → Users, choose **Add user** and create the administrator account using the college administrator's intended email. Set a strong password privately; never send it in chat.
2. The database trigger creates a profile with the Teacher role automatically.
3. In Supabase → SQL Editor, run this statement after replacing the email with the exact administrator email:
   ```sql
   update public.profiles
   set role = 'admin', is_active = true
   where lower(email) = lower('YOUR_ADMIN_EMAIL');
   ```
4. Confirm exactly one row was updated. Then sign in to the website.
5. In **Academic Setup**, create the academic session and subjects.
6. In **Staff & Access**, create teacher accounts in Supabase Authentication → Users, then assign each teacher to their class, subject and session.

## Current application foundation
- Academic sessions and ANM First Year / Second Year classes
- Subjects and teacher-to-class/session assignments
- Admin and Teacher profiles with Supabase Auth
- Student records with soft archiving and private photo storage
- Daily attendance
- Assessments, subject-wise marks and teacher remarks
- Individual printable student reports
- Row Level Security enabled on the public application tables
- Private `student-photos` storage bucket

## Safety
- GitHub Pages contains only public application code. Never commit student records or photographs.
- The browser uses a Supabase publishable key; never put a service-role or secret key in frontend code.
- Student photos remain in a private Supabase Storage bucket and are accessed using short-lived signed URLs.
- Verify access using separate Admin and Teacher accounts before adding real student data.

## Release status
The website deployment workflow and initial frontend are provided. The app still needs first-admin setup and end-to-end testing with real login accounts before it should be used for official student records.
