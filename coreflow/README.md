# CoreFlow — Campus Event Operations and Documentation Automation

A compact Web Technology Part B prototype using HTML, CSS, JavaScript, PHP 8+ and MySQL/MariaDB. No frameworks, npm, Composer or external APIs.

## Run on Windows with XAMPP
1. Install/use XAMPP with PHP 8.0 or newer. Start Apache and MySQL in the XAMPP control panel.
2. Extract this ZIP so `C:\xampp\htdocs\coreflow\index.php` exists (avoid a double nested folder).
3. Open `http://localhost/coreflow/` in a browser. On first launch the database and tables are created automatically using `config.php` (default XAMPP root user with empty password, local demonstration only). If your MySQL port/password differs, update `config.php`.
4. Create the chief coordinator account with your own email and password (minimum 8 characters). Sign in.
5. Open an event, enter dates, approved budget, advance and actual accounts requirements. Add approved users from Core team access. There is no public signup.
6. For photo uploads, XAMPP's PHP defaults may be smaller than the app limit. In XAMPP Control Panel > Apache > Config > PHP (php.ini), set `upload_max_filesize=5M` and `post_max_size=20M`, then restart Apache.

## Demonstration
- Chief creates an event and an approved documentation account, operations account, competition coordinator and finance account. Letter access is granted individually (chief and documentation have it by role).
- Create a venue permission letter, then an attendance letter with student rows `USN | Name | Branch`. Preview the generated subject, body, signatures and annexure; Print / Save PDF. CPD, transport, stalls, parking, printing/certificates and other letter categories are also available. Documentation updates physical signature status and follow-up notes.
- A competition coordinator enters venue, date, participant count, judges, results and uploads 2–3 real photos. Use only photos you are permitted to share.
- Operations enters activities, planned and actual time, notes, optional pictures and marks completed. Use the up/down arrows to change the sequence. Enter guest names, roles, movie title and expected arrival; mark Arrived only when they attend.
- Documentation opens Final report. It combines competition submissions, arrived guests and completed activities in current sequence. Review then print/save PDF.
- Finance example: approved budget ₹100,000, advance ₹40,000, advance expenses ₹12,000 and direct vendor transfer ₹17,000. Advance remaining ₹28,000; total expenditure ₹29,000; budget remaining ₹71,000. Upload bills, enter actual checklist confirmation and mark verified. Pending entries count toward submitted expenditure; verified and unverified amounts are shown separately. Export the CSV and open it with Excel, then Save As .xlsx if needed.

## Files
- index.php: PHP routes, authentication, database creation, validation, calculations, rendering and export.
- config.php: local database settings.
- style.css: responsive layout and print styles.
- app.js: conditional letter fields, delete confirmation, letter printing.
- storage/: local uploaded files; Apache denies direct web access with .htaccess. Keep Apache configuration allowing .htaccess; do not deploy using a public static server.

## Prototype boundaries
- Accounts and roles are workspace-wide, not per event. Only create accounts for trusted approved core members. Budget totals are shown only to chief/finance, individual expense submitters see their own entries. The initial chief setup is for local use; do not expose an unconfigured installation to the internet.
- Built-in letter templates approximate the college format; the exact official letterhead was not available. Edit `subject()` and `letterBody()` or the printed header to match the approved format. No DOCX template upload or electronic signing. Physical signatures and accounts compliance are manually confirmed.
- Accounts requirements are configurable text, not automatic invoice verification; no OCR. Deadline flags are local and do not send reminders. No payments are processed.
- CSV is Excel-compatible, not native XLSX. Reports are compiled from supplied notes, not AI-written. No DOCX export. Browser print produces PDF.
- PHP syntax and JavaScript syntax checked in development environment. MySQL integration and browser flows require testing in XAMPP; the development environment has no MySQL server or PDO MySQL driver. This is a lab MVP, not audited production software. Before real multi-event use, add per-event membership, account revocation/password reset, audit logs, backups, HTTPS and a formal financial approval process.
