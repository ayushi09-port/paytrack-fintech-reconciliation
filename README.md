# 💳 PayTrack - QR Payment Record & Reconciliation System

PayTrack is a lightweight, offline-first payment reconciliation and management system designed to help local merchants and small businesses track, audit, and analyze incoming UPI and QR code payments.

*Developed as a Capstone Project for the Blackbucks – NASSCOM FutureSkills Prime FinTech Virtual Internship (120 Hours | NEP-2020).*

---

🌐 Live Demo

👉 Launch PayTrack Live App on Streamlit
(Note: Because this app runs on Streamlit Community Cloud's free tier, it may go to sleep after periods of inactivity. If prompted, click "Yes, get this app back up!" and wait ~30 seconds for it to wake up.)

---

## 🚀 Features

* **Instant Transaction Recording:** Dedicated form with automatic timestamping to record payment references, amounts, customer identifiers, and status.
* **Duplicate Entry Prevention:** Built-in SQLite database constraints to block duplicate Reference IDs and ensure data integrity.
* **Audit Ledger & Search:** Real-time search across Reference IDs, Customer Names, or Order IDs, alongside status-based filtering.
* **Record Management:** Easily update payment details or permanently delete erroneous entries.
* **Daily Metrics:** Real-time totals for verified daily revenue, total entries, pending checks, and mismatched records.
* **Visual Analytics:** Interactive Plotly charts showing daily collection trends, UPI app distribution shares, and payment status breakdowns.

---

## 🛠️ Project Structure

```text
paytrack/
│
├── app.py           # Main Streamlit UI, navigation tabs, and dashboard layout
├── database.py      # SQLite database initialization, schema, and CRUD functions
├── requirements.txt # Python package dependencies
└── README.md        # Project setup and running instructions

---

📸 Application Preview

(Upload 2–3 screenshots from your report into a screenshots/ folder in your repo and update the filenames below)
• Reconciliation Dashboard: screenshots/dashboard.png
• Audit Ledger & Search: screenshots/audit_ledger.png
• Duplicate Entry Prevention: screenshots/duplicate_check.png
• Interactive Analytics: screenshots/analytics.png
