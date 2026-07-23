# Privacy Policy — Job Tracker

**Last updated:** July 23, 2026  
**Product:** Job Tracker — Auto Capture (Chrome extension)  
**Developer / contact:** [tonttu.products@gmail.com](mailto:tonttu.products@gmail.com)

This Privacy Policy describes how **Job Tracker** (“the Extension,” “we,” “us”) handles information when you install and use the Extension.

---

## 1. Summary

Job Tracker helps you capture job applications as you apply and sync them to a **Google Sheet that you own**.

- We do **not** run our own application database of your jobs.
- Job data is stored **locally in your browser** and, if you connect Google, in **your Google Drive**.
- We do **not** sell your personal information.
- We do **not** use Google Analytics, Google Tag Manager, or similar ad/analytics trackers in the Extension.

---

## 2. Who this policy applies to

This policy applies to users of the Job Tracker Chrome extension published by Tonttu Products / the contact email above.

---

## 3. Information we process

### 3.1 Information processed on your device (local storage)

The Extension may store on your device (via Chrome’s extension storage):

- Job application records you capture or add manually (for example: role title, company, salary text if detected, listing/application URLs, stage in your pipeline, notes, timestamps)
- Short-lived **draft** information while you are applying on a tab
- Sync queue / settings such as whether Google Sheets is connected and your spreadsheet ID/URL
- UI preferences related to the Extension

This data stays in your browser profile unless you clear extension data, uninstall, or sync it to Google Sheets as described below.

### 3.2 Information read from job sites (to provide the feature)

When you visit supported job or application pages, the Extension’s content scripts may read **on-page information needed to capture an application**, such as:

- Job title, company name, compensation text (when present on the page)
- Page URL and limited page text used to identify the listing
- Whether you clicked apply/start or submitted an application (button/form interaction signals)

This is used only to create or update your tracker entry and optional draft. The Extension is not designed to scrape your browsing history for unrelated sites.

### 3.3 Google account & Google Sheets (optional)

If you choose **Connect Google Sheets**, the Extension uses Google sign-in (`chrome.identity`) and requests access to:

- Create or update a spreadsheet in **your** Google Drive (typically titled “Job Tracker”)
- Read/write rows on that spreadsheet so your applications stay in sync

Google provides authentication; we do **not** receive or store your Google password.

Data written to the spreadsheet may include fields such as: id, role, company, salary, stage, source, listing URL, apply URL, notes, and timestamps.

**You control that spreadsheet.** You can open, edit, export, or delete it in Google Drive at any time. Disconnecting the Extension does not delete the spreadsheet unless you delete it yourself.

### 3.4 Information we do not intentionally collect

We do not intentionally collect:

- Payment card numbers (donations, if any, are handled by third-party sites such as Buy Me a Coffee)
- Precise GPS location
- Microphone / camera data
- Advertising identifiers for ad targeting

---

## 4. How we use information

We use the information above solely to:

- Detect apply/submit actions on supported job platforms
- Show drafts and pipeline status in the Extension UI
- Sync your applications to your Google Sheet when connected
- Improve reliability of capture on supported sites (local processing only)

We do **not** use your job application data to train public AI models, sell leads, or show third-party ads inside the Extension.

---

## 5. Legal bases (EEA/UK users)

If you are in the EEA/UK, we process data as needed to **provide the service you request** (contract/performance of the Extension’s features), and based on **your consent** where required (for example, connecting your Google account).

---

## 6. Sharing of information

### 6.1 Service providers you choose to connect

- **Google** — if you connect Sheets, job data you sync is processed by Google under [Google’s Privacy Policy](https://policies.google.com/privacy) in your Google account.
- **Buy Me a Coffee** (optional) — if you click a support/donation link, that site’s own privacy policy applies. The Extension only opens their page; it does not receive your payment details.

### 6.2 We do not sell data

We do not sell personal information.

### 6.3 Legal requirements

We may disclose information if required by law, valid legal process, or to protect rights and safety — though in normal operation job data resides on your device / your Google account, not on a Tonttu Products server.

---

## 7. Data retention

- **Local extension storage:** retained until you clear site/extension data, uninstall the Extension, or delete items in the tracker.
- **Google Sheet:** retained according to your Google account and your own deletion of the file or rows.
- Uninstalling the Extension removes local Extension storage; it does **not** automatically delete your Google Sheet.

---

## 8. Your choices & rights

You can:

- Disconnect Google Sheets from the Extension popup
- Delete jobs in the tracker UI
- Delete or edit your Google Sheet in Drive
- Uninstall the Extension at any time via `chrome://extensions`
- Request access, correction, or deletion of personal data we hold by emailing **tonttu.products@gmail.com** (note: most job data is only on your device or in your Drive)

Depending on your location, you may have additional rights under GDPR/CCPA or similar laws. Contact us to exercise them.

---

## 9. Children’s privacy

The Extension is not directed at children under 13 (or the minimum age required in your jurisdiction). We do not knowingly collect personal information from children.

---

## 10. Security

We rely on Chrome’s extension security model and Google’s account security for OAuth and Drive/Sheets access. No method of transmission or storage is 100% secure. Protect access to your browser profile and Google account.

**You are responsible for backing up anything important to you** (for example by keeping your Google Sheet, exporting it, or copying data elsewhere). See **Disclaimer** below.

---

## 10A. Disclaimer — no warranty; you use at your own risk

**Please read this carefully.**

Job Tracker is provided **“AS IS”** and **“AS AVAILABLE”**, without warranties of any kind — express or implied — including merchantability, fitness for a particular purpose, accuracy, or non-infringement.

**We are not responsible for, and you agree you will not hold us liable for**, any loss related to your use of the Extension, including but not limited to:

- Lost, missing, incomplete, duplicated, or incorrect job applications or notes  
- Failed, delayed, or partial sync to Google Sheets  
- Data lost after uninstall, clearing browser/extension storage, profile reset, or device change  
- Linking the wrong spreadsheet, creating a new sheet instead of reconnecting an old one, or editing/deleting rows in Drive  
- Changes, outages, limits, or errors from Google, Chrome, job boards, or your network  
- Missed deadlines, lost job opportunities, hiring outcomes, or career decisions  
- Any indirect, incidental, special, consequential, or punitive damages  

**You acknowledge that:**

- Local extension data can disappear when you uninstall or clear data  
- Your durable copy (if any) is the Google Sheet **you** own and manage  
- Capture depends on third-party site layouts that can change without notice  
- You should verify important applications on the employer’s site and keep your own records  

To the maximum extent allowed by law, **our total liability for any claim related to the Extension is limited to zero (US $0)** or the smallest amount your local law requires if a full waiver is not allowed.

If you do not agree, do not install or use the Extension.

*This section is a general disclaimer, not legal advice. Laws vary by location.*

---

## 11. Third-party websites & job boards

Job sites (LinkedIn, Greenhouse, Lever, Workday, Ashby, Built In, etc.) have their own privacy policies. The Extension does not control those sites.

---

## 12. International users

If you use Google services, your data may be processed in locations where Google operates. See Google’s documentation for details.

---

## 13. Changes to this policy

We may update this Privacy Policy from time to time. The “Last updated” date at the top will change when we do. Continued use of the Extension after changes means you accept the updated policy, including the Disclaimer.

---

## 14. Contact

Questions about privacy or this policy:

**Email:** [tonttu.products@gmail.com](mailto:tonttu.products@gmail.com)

---

## 15. Chrome Web Store disclosures (short)

| Topic | Practice |
|--------|----------|
| Single purpose | Auto-capture job applications and sync them to the user’s Google Sheet |
| Remote code | Not used |
| User data sold | No |
| Used for unrelated purposes | No |
| Host permissions | Used only for supported job/apply pages and Google Sheets/Drive API calls for sync |
| Warranty / liability | Extension provided AS IS; we are not liable for data loss or job outcomes (see Disclaimer) |
