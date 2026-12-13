# Hartek CNF Management System

Responsive website / installable mobile-friendly web app. The supplied `CNF(1).xlsx` was used as the business-format reference.

## Included
- Five tabs: Dashboard, CNF Generated, CNF Preparation, Closed CNFs, All Projects.
- White/navy-blue corporate UI; responsive layouts and PWA manifest/service worker.
- CNF summary mirrors the workbook's fields: project/CNF number/date, type, amendment, existing PO, vendor, item description, budget, existing/revised PO values, amendment value, GST and total incl. GST, savings/budget variance, change reasons, remarks and schedule/engineering/procurement/construction impact.
- Calculation Sheet-style line items: budget, UOM, PO-A quantity/rate, Amendment-B quantity/rate, and remarks.
- Supply and Service approval routes, conditional DGM Projects and CEO steps, comments, attachments, SCM closure remarks / PO details.
- Backend login with bcrypt password hashes and JWT, role checks, server-side project-add password, SMTP email notification and 48-hour pending-approval reminder.

## Important workflow note
The workflow configured follows the complete role sequence in the request and sends a CNF to SCM after all applicable approval levels (including CEO where the threshold/budget condition applies). The instruction about SCM after “Level 4 or Level 5” conflicts with the listed later approval levels; the implementation uses the complete listed chain to avoid bypassing Project Head / BU Head / CEO approvals.

Approval routing rules:
- Supply: Project Manager → Engineering (when quantity/engineering change) OR BD Team (new item / beyond budget) → DGM Projects (if marked applicable) → Project Head → BU Head → CEO if amount exceeds INR 25,00,000 or beyond budget → SCM.
- Service: Project Manager → Engineering / BD when applicable → DGM Projects (if applicable) → Construction Manager → Construction Head → Project Head → BU Head → CEO if amount exceeds INR 25,00,000 or beyond budget → SCM.
- SCM closes with remarks and/or PO details.

## Run locally
1. Install Node.js 18+.
2. Extract this ZIP into a deployment folder. All application source files are at the project root; no source subdirectories are used.
3. Run `npm install`.
4. Copy `.env.example` to `.env` and set `JWT_SECRET` (32+ random characters), `PROJECT_ADMIN_PASSWORD`, SMTP settings, `SCM_EMAIL`, and `DEFAULT_APPROVER_EMAIL`.
5. Create `cnf-data.json` in the root using `cnf-data.example.json` as the starting structure. Create bcrypt hashes for each user password with `node -e "console.log(require('bcryptjs').hashSync('YourStrongPassword',12))"`. Assign the exact roles used by the application: `Admin`, `Project Head`, `Project Manager`, `Engineering`, `BD Team`, `DGM Projects`, `Construction Manager`, `Construction Head`, `BU Head`, `CEO`, `SCM`.
6. Start with `npm start` and open `http://localhost:3000`.

## Deployment / security
- Deploy on a Node-capable host (e.g. a Vercel Node serverless adaptation or a persistent Node host). This package's `server.js` is an Express server; GitHub Pages alone cannot run its API, authentication, file uploads or reminder scheduler.
- For production, use a persistent database and durable private object storage instead of the included root-level JSON data file and local attachment storage. Back up data, enforce HTTPS, configure SMTP, rotate secrets, and restrict server filesystem access.
- The initiator enters the first Project Manager email in the CNF form. At each approval, the current approver must enter the next approver email before approving; the system then routes the CNF and sends the next email. This keeps each next-step recipient explicit. For production, replace free-text routing with a controlled role/user directory and enforce role-to-user assignment.
- The requested literal password `HARTEK` is not embedded in the source. Configure a strong `PROJECT_ADMIN_PASSWORD` server-side instead; a shared hard-coded password in browser code is visible to every user and is not a secure access control. Only a user with the `Project Head` role can add a project; the backend validates both role and server-side password.
- Email is not sent until SMTP credentials are configured. The reminder worker runs while the Node process is running; use a persistent process / scheduled job in production.
- Uploaded documents are limited to 15 MB each and a safe extension allowlist. Add antivirus scanning and private object storage before production use.

## Known production hardening still required
This is a deployable starter implementation, not a fully audited enterprise system. Replace JSON persistence with a transactional database, add administrator user-management UI, enforce per-project access policies, configure all role mailboxes, add audit-log retention, virus scanning, backup/restore, and test SMTP and reminder delivery in your hosting environment before operational rollout.
