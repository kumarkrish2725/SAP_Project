# 🔄 Procure-to-Pay (P2P) — SAP MM Capstone Project

> **KIIT Deemed to be University | Data Engineering 2025–26**
> Krish Kumar · Roll No. 2305705

A complete, end-to-end implementation of the **Procure-to-Pay cycle** using **SAP MM on S/4HANA**, built for a fictional mid-size electronics company — *TechNova Electronics Pvt. Ltd.*

---

## 📌 Project Overview

Most mid-sized companies struggle with procurement because their buying process is either paper-based or handled through disconnected systems. This project solves that by implementing a **fully system-driven P2P cycle** in SAP — from the moment a department raises a need, all the way to the vendor receiving payment.

### 🏢 Company Profile

| Field | Value |
|---|---|
| Company | TechNova Electronics Pvt. Ltd. |
| Company Code | TN01 |
| Purchasing Org | PO01 |
| Purchasing Group | PG1 |
| Plant | PL01 |
| Storage Location | SL01 |

---

## 🔁 P2P Process Flow

```
Purchase Requisition → RFQ → Purchase Order → Goods Receipt → Invoice Verification → Vendor Payment
     (ME51N)          (ME41)    (ME21N)          (MIGO)           (MIRO)               (F-53)
```

### Step-by-Step Breakdown

| # | Step | T-Code | Document Created | Module |
|---|------|--------|-----------------|--------|
| 1 | Purchase Requisition | ME51N | PR Document | MM |
| 2 | Request for Quotation | ME41 | RFQ / Vendor Quote | MM |
| 3 | Purchase Order | ME21N | Standard PO | MM |
| 4 | Goods Receipt | MIGO | GR Doc + FI Entry | MM + FI |
| 5 | Invoice Verification | MIRO | Vendor Invoice Doc | MM + FI |
| 6 | Vendor Payment | F-53 | Payment Doc (KZ) | FI |

---

## ⚙️ Key Features

### ✅ 3-Way Match via MIRO
Before any invoice is posted, SAP cross-checks:
- **Purchase Order** (what was agreed)
- **Goods Receipt** (what was received)
- **Vendor Invoice** (what is being billed)

Mismatches beyond tolerance are automatically flagged and blocked.

### ✅ Auto Pricing with 18% GST
Purchasing Info Records store vendor-specific base prices + GST (MWST condition type). Tax auto-populates on every PO — no manual calculation needed.

### ✅ MM + FI + CO Integration
- Every GR posts inventory debit + GR/IR credit automatically
- Invoice posting clears GR/IR and creates vendor payable in FI-AP
- Cost centre (CC-IT-01) assigned at PR level flows through to CO

### ✅ Release Strategy on High-Value POs
POs crossing INR 5,00,000 are blocked for manager approval before transmission to vendor.

### ✅ Full Audit Trail
Every document from PR → Payment is linked. Complete history visible via `ME2M` or `ME80FN`.

---

## 📋 Scenario Details

**Material:** MAT002 — Network Switch Pro
**Quantity:** 100 units
**Vendors Evaluated:** V001 (NetCore Supplies), V002, V003
**Winning Vendor:** V001 — NetCore Supplies (best price + 7-day delivery)
**Unit Price:** INR 8,500
**GST:** 18% (MWST)
**Invoice Total:** INR 10,03,000
**Payment Terms:** Net 30

---

## 🧰 Tech Stack

| Tool / Technology | Version | Purpose |
|---|---|---|
| SAP S/4HANA | 2023 (Sandbox) | Main ERP system |
| SAP MM Module | — | Core P2P process |
| SAP FI Integration | — | Payables, GR/IR, payments |
| SAP CO Integration | — | Cost centre assignments |
| SAP Fiori Launchpad | — | Browser-based UI |
| SAP GUI | 7.70 | Desktop transaction client |
| Purchasing Info Record | — | Vendor pricing & GST storage |

---

## 📁 Repository Structure

```
p2p-sap-capstone/
│
├── README.md                   ← You are here
├── docs/
│   ├── process-flow.md         ← Detailed step-by-step documentation
│   ├── org-structure.md        ← SAP organisational setup
│   └── master-data.md          ← Material & vendor master data config
│
├── assets/
│   └── p2p-flow-diagram.png    ← Process flow diagram
│
├── index.html                  ← Interactive project showcase page
└── report/
    └── P2P_Capstone_Report.pdf ← Full project report
```

---

## 🔮 Future Improvements

1. **SAP Ariba Integration** — Online RFQs, digital contracts, supplier scorecards
2. **OpenText VIM / Invoice Scanning** — Auto-read vendor invoices; trigger 3-way match without manual entry
3. **EDI/IDOC Integration** — Direct PO and GR exchange between TechNova and vendors
4. **F110 Automatic Payment Program** — Batch & schedule payments by due date
5. **SAP Analytics Cloud Dashboard** — Live spend analytics by vendor, category, and plant

---

## 🎓 About

**Submitted by:** Krish Kumar (Roll No. 2305705)
**Programme:** Data Engineering 2025–26
**University:** KIIT Deemed to be University
**Submission Date:** April 21, 2026

---

## 📄 License

This project is submitted as an academic capstone. All SAP transaction data is fictional and created in a sandbox environment for educational purposes.
