# NSMS – Nursing Student Management System

**Parvatibai School of Nursing, Wardha**

A mobile-first website for ANM First Year and Second Year student records, attendance, assessments, marks, teacher remarks and printable individual academic reports.

## Live backend
- Supabase project: `vwsbjycnzlkwvutsrsys` (Mumbai / ap-south-1)
- Project URL: https://vwsbjycnzlkwvutsrsys.supabase.co
- Frontend entry point: `index.html`
- No build step or framework required.

## Current foundation
- Academic sessions
- ANM First Year and ANM Second Year classes
- Subjects and teacher-to-class/session assignments
- Admin and Teacher profiles with Supabase Auth
- Student records with soft archiving and private photo storage
- Daily attendance
- Assessments, subject-wise marks and teacher remarks
- Individual printable student report
- Row Level Security enabled on the public application tables
- Private `student-photos` storage bucket
- Security advisor check currently reports no security findings

## Deploy the website with Cloudflare Pages
1. Sign in to Cloudflare and open **Workers & Pages**.
2. Select **Create application → Pages → Connect to Git**.
3. Connect GitHub and choose `tejaswase-glitch/nsms-college`.
4. Set production branch to `main`.
5. Framework preset: **None**.
6. Build command: leave blank.
7. Build output directory: `/` (repository root).
8. Save and deploy. The app is a static `index.html` website and connects directly to the Supabase project above.

Do not add a Supabase service-role or secret key to Cloudflare Pages or GitHub. The browser code uses only the project's publishable key.

## First administrator setup
1. In Supabase Dashboard → Authentication → Users, choose **Add user** and create the college administrator's account using the intended email address. Set a strong password privately; never send it in chat.
2. The database trigger creates a profile with the Teacher role automatically.
3. In Supabase → SQL Editor, run this statement after replacing the email with the exact administrator email:
   ```sql
   update public.profiles
   set role = 'admin', is_active = true
   where lower(email) = lower('YOUR_ADMIN_EMAIL');
   ```
4. Confirm exactly one row was updated. Then sign in to the deployed website.
5. In **Academic Setup**, create the academic session and subjects.
6. In **Staff & Access**, create teacher accounts in Supabase Authentication → Users, then assign each teacher to their class, subject and session.

## Important safety notes
- Never publish student information or photographs in GitHub.
- Never put a Supabase secret/service-role key in frontend code.
- Student photos are stored in a private bucket and served with short-lived signed URLs.
- Student records are archived rather than permanently deleted.
- Set up and periodically verify Supabase backups before using real student records.

## Release status
**Backend foundation and initial responsive frontend are present.** The repository is ready for static hosting configuration. Before using real student data, complete deployment and test the full workflow with separate Admin and Teacher accounts on mobile and desktop. Verify student create/edit/archive, photo upload, attendance, marks, remarks, permissions and printable reports.
