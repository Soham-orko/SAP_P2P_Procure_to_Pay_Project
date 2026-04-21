# 📦 SAP MM — Procure-to-Pay (P2P) Simulation

> **KIIT University | SAP Capstone Project | LTIMindtree Campus Left Shift Program**

**Soham Mishra** · Roll No: `2328048` · Branch: CS & SE · Batch: 2027 B.Tech

---

## 📌 About This Project

This project simulates the complete **Procure-to-Pay (P2P)** cycle in SAP MM (Materials Management) using Python — no SAP system installation required. Every step mirrors real SAP transactions, T-Codes, and database tables, making it a fully functional academic demonstration of the end-to-end purchasing workflow for a fictitious company, **Technook Industries Pvt. Ltd.**

---

## 🔄 P2P Process Flow

```
Org Structure Setup  →  Master Data  →  Purchase Requisition (ME51N)
       ↓
Request for Quotation (ME41)  →  Quotation Comparison (ME49)
       ↓
Purchase Order (ME21N)  →  Goods Receipt (MIGO)
       ↓
Invoice Verification (MIRO)  →  Vendor Payment (F-53)
```

---

## 🗂️ Notebook Structure

| Cell | Step | SAP T-Code | SAP Tables |
|------|------|-----------|------------|
| 0 | Install & Import Libraries | — | — |
| 1 | Organisational Structure Setup | OX02 / OX10 / OX08 | T001, T001W |
| 2A | Material Master | MM01 | MARA, MARC, MBEW |
| 2B | Vendor Master | XK01 | LFA1, LFB1, LFM1 |
| 3 | Purchase Requisition (PR) | ME51N | EBAN |
| 4 | Request for Quotation (RFQ) | ME41 | EKKO, EKPO |
| 5 | Quotation Comparison & Vendor Selection | ME49 | EKKO |
| 6 | Purchase Order (PO) | ME21N | EKKO, EKPO |
| 7 | Goods Receipt (GR) + Stock Update + FI Entry | MIGO | MKPF, MSEG, MARD |
| 8 | Invoice Verification — 3-Way Match | MIRO | RBKP, RSEG |
| 9 | Vendor Payment + Account Clearing | F-53 | BKPF, BSEG |
| 10 | Full Audit Trail + Financial Summary | — | — |

---

## 🏢 Fictitious Company

| Field | Value |
|-------|-------|
| Company Name | Technook Industries Pvt. Ltd. |
| Company Code | TIN |
| Plant | KI01 — Bhubaneswar Main Plant |
| Storage Location | SL01 — Raw Materials Store |
| Purchasing Org | PO01 — Central Purchasing Org |
| Currency | INR |

---

## 💰 Financial Summary

| Description | Amount (INR) |
|-------------|-------------|
| Net Material Value | 50,200.00 |
| GST @ 18% | 9,036.00 |
| **Total Invoice Amount** | **59,236.00** |
| GR/IR Account (Post-Clearing) | 0.00 |
| Vendor Account (Post-Payment) | 0.00 |

---

## 🚀 How to Run

### Option 1 — Google Colab (Recommended)

1. Click the button below or go to [colab.research.google.com](https://colab.research.google.com)
2. Select **File → Upload Notebook**
3. Upload `2328048_SAP_P2P_Procure_to_Pay.ipynb`
4. Click **Runtime → Run All** (`Ctrl + F9`)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com)

### Option 2 — Run Locally

```bash
# Clone the repository
git clone https://github.com/<your-username>/SAP-P2P-Project.git
cd SAP-P2P-Project

# Install dependencies
pip install pandas tabulate

# Launch Jupyter
jupyter notebook 2328048_SAP_P2P_Procure_to_Pay.ipynb
```

### Dependencies

```
pandas
tabulate
```

> All dependencies are installed automatically in **Cell 0** of the notebook when running in Colab.

---

## 📊 Sample Output

```
📦 PURCHASE ORDER — T-Code: ME21N (SAP Tables: EKKO, EKPO)
═══════════════════════════════════════════════════════════════
  PO Number    : 4500012345
  Vendor       : V-5001 — Tata Steel Supplies
  Currency     : INR
  Payment Terms: NT30

╒═══════════╤═══════════════════════╤═════╤═══════╤══════════════╕
│ Material  │ Description           │ Qty │ UoM   │ Net Value    │
╞═══════════╪═══════════════════════╪═════╪═══════╪══════════════╡
│ MAT-1001  │ Industrial Steel Rod  │ 500 │ KG    │ 41,000.00    │
│ MAT-1002  │ Copper Wire (100m)    │  20 │ EA    │  9,200.00    │
╘═══════════╧═══════════════════════╧═════╧═══════╧══════════════╛

  Net Value (before tax) :  ₹50,200.00
  GST @ 18%              :   ₹9,036.00
  GROSS TOTAL            :  ₹59,236.00
```

---

## 🛠️ Tech Stack

- **Python 3.x** — Core simulation language
- **pandas** — SAP table representation as DataFrames
- **tabulate** — ALV-style formatted output
- **Google Colab** — Cloud execution (no local setup needed)
- **Jupyter Notebook** — Cell-by-cell structured walkthrough

---

## 📁 Repository Structure

```
SAP-P2P-Project/
│
├── 2328048_SAP_P2P_Procure_to_Pay.ipynb   # Main simulation notebook
├── SAP_P2P_Documentation_Soham.docx       # Project documentation (Word)
├── README.md                              # This file
```

---

## 📚 Key SAP Concepts Covered

- **Organizational Structure** — Company Code, Plant, Purchasing Org, Purchasing Group
- **Master Data** — Material Master (MM01), Vendor Master (XK01)
- **Procurement Cycle** — PR → RFQ → Quotation Comparison → PO → GR → Invoice → Payment
- **3-Way Match** — PO ↔ Goods Receipt ↔ Vendor Invoice validation in MIRO
- **Automatic FI Postings** — GR/IR clearing, Input Tax (GST ITC), Vendor AP, Bank clearing
- **Movement Types** — 101 (GR against PO)
- **SAP Tables** — EKKO, EKPO, EBAN, MKPF, MSEG, RBKP, RSEG, BKPF, BSEG, LFA1, MARA

---

## 📄 License

This project is submitted as an academic capstone project for **KIIT University** under the LTIMindtree Campus Left Shift Program. Not intended for commercial use.

---

*Submitted by **Soham Mishra** | Roll No: 2328048 | KIIT University | April 21, 2026*
