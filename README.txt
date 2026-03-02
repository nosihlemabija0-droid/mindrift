INVOICE DOCUMENT MANAGEMENT SYSTEM (Frontend Prototype)

How to Run:
1) Open the folder.
2) Double-click login.html (or open with VS Code Live Preview).
3) Use demo accounts below.

Demo Accounts (password for all: 1234)
- admin@test.com
- reviewer@test.com
- manager@test.com
- finance@test.com

Core Features Implemented:
- Authentication & role-based access (admin/reviewer/manager/finance)
- Upload invoices and credit notes (type validation)
- AI Extraction (Simulated):
  For academic demonstration, extracted fields are captured through the upload form.
  This simulates AI extraction output (vendor, date, amount, VAT, invoice number).
- Duplicate Detection:
  1) Invoice number match (primary)
  2) Vendor + amount match (secondary)
  Duplicate documents are flagged and cannot be approved.
- 3-Step Approval Workflow:
  Stage 1: Reviewer approve/reject
  Stage 2: Manager approve/reject
  Stage 3: Finance/Admin final approval
  Status tracking: Pending / Approved / Rejected
- Reports:
  Filters by date range, vendor, status
  Spend summary, VAT totals, top vendors
  Export CSV (Excel compatible) via “Export CSV”
- AI Insights (Rule-Based):
  - Monthly spend trend (approved documents)
  - Top vendor spend
  - Anomaly detection: approved invoice amount > 2× average

Notes:
- This is a secure frontend prototype using browser localStorage for persistence.
- For production, a backend + database + OCR/OpenAI extraction would be connected.