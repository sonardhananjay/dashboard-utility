# Job Search Dashboard — Step-by-Step User Guide

## 1. Prerequisites
- A current desktop or mobile browser (Chrome, Edge, Firefox or Safari).
- Application dates, company names, job titles and ideally requisition IDs from your existing records.
- Optional: Excel, Google Sheets or another spreadsheet editor for preparing a CSV.
- No account, installation, database, paid API, email access or programming experience is necessary.
- Do not add credentials, government IDs, financial records, full resumes or sensitive attachments.

## 2. Open the application
**Online:** https://job-search-dashboard-ds.djay1984.chatgpt.site

**Offline:** Download the repository as a ZIP, extract it, and open `index.html` with a browser. The application is self-contained. Browser restrictions may limit storage when opening a local file; export backups before closing.

## 3. Try the sample
1. Download `sample.csv` from this repository.
2. Click **Import CSV**, select that file, and wait for the added/duplicate/invalid summary.
3. Verify the five KPIs: 4 confirmed applications, 2 verified registrations, 1 awaiting response, 2 positive outcomes, 1 rejection. There are 9 total ledger rows (including 2 unverified applications and 1 unverified registration).
4. View the daily trend, outcomes, sources, countries and follow-up/verification charts.
5. Try searching for "Cedar" or filtering for "Interview." The filtered dashboard and ledger should update.
6. To use real data, first export any real records. Remove only fictional rows individually, or if the ledger contains exclusively sample data, click **Clear all local records** and confirm.

## 4. Prepare your own CSV
1. Open `blank-template.csv` in Excel or import it into Google Sheets.
2. Keep the header row unchanged. Add exactly one row per application or career account registration. Use real evidence (receipts, sent email or portal history).
3. Set date format to `YYYY-MM-DD` (e.g. `2027-01-02`). If Excel converts it to a regional date, set the custom date format before saving.
4. For applications, enter role or job ID. For registrations, enter the employer/portal as company and optionally "Career account" as role; you can leave job ID empty.
5. Use the exact status choices below. Uncertain applications should be **Needs verification** or **Pending submission**, not Confirmed.
6. Save/download as **CSV UTF-8 (comma-delimited)**. Use a single sheet; do not upload .xlsx directly.

## 5. CSV column reference

| Header | Description | Example / allowed values |
|---|---|---|
| date | Date applied or registered; required | 2027-01-02 |
| company | Company or career portal; required | Example Ltd |
| role | Job title or account label | QA Manager |
| job_id | Requisition ID; useful for deduplication | REQ-101 |
| location | City or work location | Pune |
| country | Country or region | India |
| source | Source or channel | Official portal, LinkedIn, Recruiter email, Naukri |
| type | Application or account | Application / Registration |
| verification | Evidence of submission or registration | Confirmed / Needs verification / Pending submission |
| outcome | Latest confirmed result | Pending / Unknown / Shortlisted / Interview / Offer / Selected / Rejected / Closed / Withdrawn / Registered |
| follow_up | Follow-up sent status | Yes / No / Not applicable |
| link | Optional job or career portal URL | https://example.com/jobs |
| notes | Evidence description, action, or brief note | Confirmation email received |

Required: company, valid ISO date, and role or job_id for applications. Include all supplied headers for consistent imports. Unknown verification values are treated as **Needs verification**.

## 6. Generate the dashboard
1. Open the app.
2. Select **Import CSV** and choose the completed CSV; it is merged with existing browser-local records.
3. Review the import summary. Duplicates are matched by record type + company + job ID, or company + role + location if no job ID is supplied. Registrations are matched by company.
4. Check the ledger and edit any entries that need correction.
5. Select start/end date, search by company or role, or use the outcome filter. Click **Reset filters** to show all records.

## 7. Understand the metrics
- **Confirmed applications:** application rows with Confirmed verification, after duplicate checks.
- **Career registrations:** registration rows with Confirmed verification.
- **Awaiting response:** confirmed applications marked Pending or Unknown.
- **Positive outcomes:** confirmed applications marked Shortlisted, Interview, Offer or Selected (one current outcome per application).
- **Rejections:** confirmed applications marked Rejected.
- Drafts and unverified records remain in the ledger but are excluded from confirmed KPIs.
- **Activity over time** shows up to the last 31 active dates within the chosen range; the peak indicates the highest verified application count.
- **Sources and countries** show where verified applications were submitted.
- **Follow-up and verification** shows the number sent, awaiting follow-up, and the unverified records requiring checks.

## 8. Maintain the tracker
- Click **Add record** to enter an application or registration directly.
- Click **Edit** in the ledger when an employer replies; update verification, outcome, follow-up and notes using factual evidence.
- Importing the same row again will skip it, not overwrite it. Edit the existing row to update its outcome. If changing a job ID, check for duplicates manually.
- Click **Delete** to remove a mistaken record. Confirm the deletion.
- Use **Export records** to make regular CSV backups. Export includes all records, not just the current filtered view.
- Use **Print / save PDF** to create a visual report from the current filtered dashboard. Choose Save as PDF in the browser print dialog.

## 9. Privacy and limitations
- Data stays in the current browser profile and origin. It is not uploaded to a server. The public application itself contains no user's real data.
- Use separate browser profiles/devices where separate records are needed.
- The app does not scan inboxes, scrape job boards, fetch live outcomes, or send follow-ups automatically.
- Browser data clearing may erase the dataset; back up regularly.
- Only record the minimum information needed. Do not enter sensitive identity documents or passwords.

## 10. Troubleshooting
| Problem | Remedy |
|---|---|
| Zero confirmed applications | Check type and verification fields; ensure date filters include your records. |
| Invalid rows | Use ISO dates, company, role or job ID, and comma-delimited UTF-8 CSV. |
| Duplicate skipped | Edit the existing ledger row; use distinct requisition IDs for separate jobs. |
| CSV opens with wrong columns | Export again as UTF-8 comma-separated CSV; quote fields containing commas. |
| Missing data after switching device | Import your exported CSV backup on the new browser/device. |
| PDF button shows print dialog | Select Save as PDF as the printer destination. |
