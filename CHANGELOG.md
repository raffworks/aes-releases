# AES Desktop Changelog

## [15.0.3 Aero](https://github.com/raffworks/aes-releases/releases/tag/v15.0.3) · 23 December 2026

- The confirmed sender and Dry run decisions stay attached to the reviewed batch. If files change, check the new selections before sending.
- Excel matching respects simple leading-zero identifiers on the first worksheet. AES checks for duplicate deliveries across renamed workbooks.
- Mailbox switches no longer change the sending account. Large batches, reports, draft recovery, backups and interrupted jobs have been improved.
- Diagnostics checks Gmail send access. If Google needs renewed permission, use Settings → Connect Google and allow sending. The update notification retries after network interruptions and waits for open dialogs.
- Finish or cancel pending jobs before installing. From 15.0.2, choose Update Now or About → Check for updates. From 15.0.0 and 15.0.1, close AES and open the verified file once. Resume interrupted 15.0.3 jobs with this release or newer.
- [Windows x64, unsigned](https://github.com/raffworks/aes-releases/releases/download/v15.0.3/AutomatedEmailSender.exe) · [SHA-256](https://github.com/raffworks/aes-releases/releases/download/v15.0.3/SHA256SUMS.txt) bdf9ffaa800fc2b68706b504e65ad0dfb8aa0614e3b8b86ccdc805ab89980513

## [15.0.2 Aero](https://github.com/raffworks/aes-releases/releases/tag/v15.0.2) · 21 December 2026

- Update Now backs up the current app and data, verifies the download and restarts AES in place. If startup fails, the updater attempts to restore the previous version.
- Later keeps the sidebar reminder visible even when collapsed. After batch waits for active delivery to finish.
- From 15.0.0 or 15.0.1 choose About → Check for updates → Download and verify. Close AES and open the verified file once.
- [Windows x64, unsigned](https://github.com/raffworks/aes-releases/releases/download/v15.0.2/AutomatedEmailSender.exe) · [SHA-256](https://github.com/raffworks/aes-releases/releases/download/v15.0.2/SHA256SUMS.txt) 32d27cdb42dfcba70acb61132f3d8400ebaac89c3049f0459fe235749d161649

## [15.0.1 Aero](https://github.com/raffworks/aes-releases/releases/tag/v15.0.1) · 21 December 2026

- Restores Connect Google on new installations without an extra configuration file. Choose Settings → Connect Google, select an account and approve sending.
- From 15.0.0, select About → Check for updates → Download and verify. Close AES and open the verified EXE. From 14.1.1, finish pending jobs and select Update Now.
- [Windows x64, unsigned](https://github.com/raffworks/aes-releases/releases/download/v15.0.1/AutomatedEmailSender.exe) · [SHA-256](https://github.com/raffworks/aes-releases/releases/download/v15.0.1/SHA256SUMS.txt) 3df816a7b0a07b1bf50f2db4e2c42680b704a4bec14ea1fc38762197bb4986b3

## [15.0.0 Aero](https://github.com/raffworks/aes-releases/releases/tag/v15.0.0) · 21 December 2026

- Collapse the sidebar to icons, switch themes and see colour-coded diagnostic results.
- Review duplicate recipients and attachment matches before sending. Resume interrupted batches from Log after checking uncertain rows in Sent.
- Mailbox waits for Open Gmail when using Google Connect. Gmail and Yahoo App Password accounts can read messages in AES.
- Finish v14 jobs and close the Aero beta before updating. Windows x64 requires Microsoft Edge WebView2. New Google authorizations require a separate approved configuration from RaffWorks.
- [Windows x64, unsigned](https://github.com/raffworks/aes-releases/releases/download/v15.0.0/AutomatedEmailSender.exe) · [SHA-256](https://github.com/raffworks/aes-releases/releases/download/v15.0.0/SHA256SUMS.txt) 7c190fc85e35b8351782be91d8f0073191f169261909da955aff50fd5bc51495

## [14.1.1](https://github.com/raffworks/aes-releases/releases/tag/v14.1.1) · 20 December 2026

- Choose any saved account in Diagnostics without changing the sender in Send Emails. Check Google and Check SMTP send no messages.
- Mailbox reuses the App Password saved in Settings for supported Gmail and Yahoo accounts. For an account added with Connect Google, select it in Mailbox and choose Connect Mailbox to save a separate Gmail App Password once.
- The Google sign-in page tries to close automatically. If your browser keeps it open, you can close it manually.
- [Windows x64, unsigned](https://github.com/raffworks/aes-releases/releases/download/v14.1.1/AutomatedEmailSender.exe) · [SHA-256](https://github.com/raffworks/aes-releases/releases/download/v14.1.1/SHA256SUMS.txt) `c76e7480ad58bca4801693dbc30cc805f77d79c350a54986a4daaabe5796c159`

## [14.1.0](https://github.com/raffworks/aes-releases/releases/tag/v14.1.0) · 20 December 2026

- Connect Google authorizes sending email and attachments through the Gmail API without an App Password. Reading mail requires a separate connection.
- The Log shows **Provider accepted** for Gmail and SMTP submissions. A message can still bounce after acceptance.

## [14.0.1](https://github.com/raffworks/aes-releases/releases/tag/v14.0.1) · 28 November 2026

- Dry run opens Batch activity. Batches support project titles, skipped rows identify missing recipients, and retry and resume actions follow the batch state.

## [14.0.0](https://github.com/raffworks/aes-releases/releases/tag/v14.0.0) · 27 November 2026

- Updated the workspace for composing emails, reviewing batches and managing senders. Settings prompts before leaving unsaved changes.

## [13.1.5](https://github.com/raffworks/aes-releases/releases/tag/v13.1.5) · 26 November 2026

- Added Mailbox to AES Desktop for Windows x64.

## v13.0.1 — SMTP Timeout Reliability (17 November 2026)

- Increased desktop SMTP socket timeout from 30 to 60 seconds to tolerate slower connections.
- Kept existing SMTP retry, uncertain-delivery handling, and provider limits unchanged; this patch does not guarantee delivery.
- Windows x64 portable EXE, unsigned. SHA-256: `53b477201b6ed69478a52dad69507b8b2b2683edbffef7209782c6f56f7b3bf4`.
- Windows build, source checks, EXE metadata, checksum, and published asset integrity verified. Live Gmail sending was not tested.
- Source commit: `raffworks/AES@abc989ddfa0a19ec4a4290ab72ff253fd047b8e9`.

## v13.0 — Desktop Reliability (1 November 2026)

- Protects saved SMTP credentials using Windows DPAPI with migration from older AES configurations.
- Adds a local SQLite batch journal and Resume Pending Batch. Previously accepted rows are not automatically resent; uncertain submissions require review.
- Introduces connection and SMTP login Diagnostics with immediate progress feedback and privacy-safe reports.
- Separates License and About information, improves transient SMTP retries and updater rollback safeguards.
- Windows EXE metadata now lists RaffWorks Digital Services.
- Keeps scheduled sending behavior unchanged (no persistent scheduling).
- Windows x64 portable EXE, unsigned. SHA-256: `ce0598dc06da0e921f89b5d0defbe1a634c92c69691bc39399e94da7acdd6f50`.
- Windows build checks passed; automated tests do not replace real Windows SMTP and batch-resume testing.


## v12.8 — Stabilization Update (31 October 2026)

### Reliability
- Improved support for SMTP over SSL on port 465 and STARTTLS on port 587, including appropriate connection handling and timeout.
- Added an explicit **Needs review** result for uncertain SMTP submissions or partially refused recipients. These attempts are not automatically retried, to help prevent duplicate emails.
- Updated summary reporting to include the **Needs review** status.

### Updates and security
- Improved version comparison so the desktop offers an update only when a newer numeric version is available.
- Auto-update now requires a valid SHA-256 checksum from the license server before replacing the installed EXE. When verification metadata is unavailable, the application opens the download page instead.
- Published the Windows x64 desktop application as `AutomatedEmailSender.exe`.

### Compatibility
- Kept the existing **Exact**, **Contains**, and **Starts With** matching workflows.
- Preserved license and settings storage under `%APPDATA%\AES` as in v12.7.
- This release does not introduce Billplz or Stripe checkout in the desktop application.

### Release file integrity
- Windows EXE SHA-256: `7e77aea0106f4a721b2b01c7558297beef83b226a8c3658ea8877e90a6700839`
- File size: 48,641,770 bytes.
- Source for this desktop build: `raffworks/AES`, stabilization review branch `fix/admin-manual-portal-20261030`, tested Windows build SHA `106dd14d26f061573e7a8911ff51f65d307f3f1b`.

**Note:** Changes to the Admin Page, Customer Portal and server in AES PR #1 are separate from the desktop EXE release and are not deployed merely by publishing v12.8.

## v12.7 — Previous release (2 October 2026)
- Added Setup & User Guide links in Settings and About.
- Updated schedule sending to choose date, hour, and minute from dropdowns; a new schedule replaces a previous one.
