# SAP S/4HANA Materials Management (MM) Portfolio

Hands-on SAP S/4HANA (Client 400) execution walkthroughs covering end-to-end **Procure-to-Pay (P2P)**, **Subcontracting**, and **Special Procurement** cycles, master data governance, inventory movements, and MM-FI integration.

- **Candidate:** Anish Andhyal | B.Tech CSE (2025) | Solapur / Pune, Maharashtra
- **Focus Areas:** SAP S/4HANA MM End-User, Procurement & Sourcing, Master Data Governance, Inventory & Stock Reconciliation

## Projects

### 1. [End-to-End Procure-to-Pay (P2P) Cycle Execution](./Complete%20P2p%20Cycle.pdf)
- **Master Data & Sourcing:** `MM01`, `BP` (`FLVN00` / `FLVN01`), `ME11`, `ME01`, `MD04`
- **Procurement & Goods Receipt:** `ME51N`, `ME54N`, `ME41` / `ME47` / `ME49`, `ME21N` (`PB00`, `RA00`, `FRA1`), `MIGO` (Movement Type `101`)
- **Invoice & Accounting:** `MIRO`, `MRBR`, `F-53`, `FBL1N`, MM-FI integration (`BSX`, `WRX`, `FR2`)

### 2. [Subcontracting Procurement Cycle & Component Stock Reconciliation](./Complete%20Subcontracting%20Process.pdf)
- **Master Data & BOM:** `MM01` (`ROH` & `FERT` Material `230000000889`, Valuation Class `7920`, Special Procurement `30`), `BP` Vendor (`2000000995` / Kawasaki), `ME11` (Category `L`, Info Record `66009586`), `CS01` (Usage `1`, Item Category `L`)
- **Procurement & Stock Movements:** `ME51N` (PR `9000000638`, Category `L`), `ME21N` (Subcontracting PO `7000000040`, Category `L`), `MB52`, `MIGO` (Movement Type `541` transfer posting `4900002180` & Movement Type `101` + `543` goods receipt/component consumption `5000004236`)

### 3. [Consignment Process (101K / 411K / MRKO)](./Consignment_Process.pdf)
- **Master Data & Sourcing:** `MM01` (Raw Material), `BP` (Vendor Creation), `ME11` (Consignment PIR)
- **Procurement & Settlement:** `ME51N` (PR), `ME21N` (Consignment PO - Category `K`), `MIGO` (`101K` vendor-owned stock intake & `411K` transfer posting to own stock), `MRKO` (Consignment Settlement)

### 4. [Pipeline Process (201P / MRKO)](./Pipeline_Process.pdf)
- **Master Data:** `MM01` (Pipeline Material), `BP` (Vendor Creation), `ME11` (Pipeline PIR)
- **Consumption & Settlement:** `MIGO` (`201P` goods issue / consumption posting), `MRKO` (Automated Pipeline Settlement)

### 5. [Automatic PO Creation via Purchase Requisition (ME59N)](./Automatic_PO_ME59N.pdf)
- **Configuration & Prerequisites:** `MM02` (Auto PO indicator in Material Master), `BP` (Auto PO indicator in Vendor Master), `ME11` (PIR)
- **Execution:** `ME51N` (PR with assigned source), `ME59N` (Automatic PO generation), `MIGO` (Goods Receipt)

### 6. [Outline Agreements — Contracts (MK / WK) & Scheduling Agreements](./Outline_Agreement.pdf)
- **Contracts (`MK` Quantity & `WK` Value Based):** `MM01`, `BP`, `ME31K` (Contract Creation), `ME21N` (Release Order / PO), `ME33K` (Stock & Value Check), `MIGO` (GRN)
- **Scheduling Agreements:** `ME31L` (Create Scheduling Agreement), `ME38` (Maintain Delivery Schedule Dates)

### 7. [Returnable Transport Packaging (RTP) Process (LEIH)](./RTP_Process_LEIH.pdf)
- **Master Data & Ordering:** `MM01` (Raw Material), `BP`, `ME51N` (PR), `ME11` (PIR), `ME21N` (PO), `MM01` (`LEIH` Material Type)
- **Stock Movements & Return:** `MIGO` (`501M` receipt of RTP stock), `MMBE` (Stock Overview Check), `MIGO` (`502M` return delivery to vendor)

### 8. [Procurement Planning & Strategy Development (Week 1)](./Week1_Procurement_Planning.docx)
- **Scope & Master Data:** SG Group (`2608`), SG Plant (`2606`), Purchasing Org (`2700`), Material Group (`0001`) — Airpods (`33644`) & Chargers (`33645`), and approved vendors Bharat Electronics (`2000000924`) & Pune Tech Solutions (`2000000925`).
- **Strategic Sourcing & Cost Optimization:** 100-point weighted supplier scorecard, RFQ bidding & price comparison (`ME41`, `ME47`, `ME49`), and landed-cost conditions (`PB00`, `RA00`, `FRA1`).
- **Risk Governance, P2P & KPIs:** Dual-vendor Source List (`ME01`), PR release strategy (`ME54N`), three-way match & payment clearing (`MIGO`, `MIRO`, `MRBR`, `F-53`, `FBL1N`), and KPI tracking (`MD04`, `MB52`, `ME2L`, `ME5A`, `MIR4`).

### 9. [Master Data Management & Governance (Week 2)](./Week2_Master_Data_Management.docx)
- **Scope & Data Structure:** Mapped the SG Group (`2608`), Plant (`2606`), SLoc (`0001`), and Purchasing Org (`2700`) hierarchy across Material Master (`MM01`/`MM02`/`MM17`/`MM60`), Business Partner (`BP` — `FLVN00`/`FLVN01`), Purchasing Info Records (`ME11`/`ME12`), Source Lists (`ME01`), Quota Arrangements (`MEQ1`), and BOMs (`CS01`) for Airpods (`33644`) & Chargers (`33645`).
- **Data Integrity & Governance Framework:** Addressed duplicate vendor records, unit-of-measure conversions, valuation classes (`BSX`/`WRX`/`PRD`), and stale PIR prices using `OMS9` field validations, maker-checker approvals, controlled mass changes (`MM04`/`MM06`/`XK06`), and a 99% master data accuracy target.
- **Integration & Impact:** Connected clean master data across MM-FI/CO (`OBYC`), MM-PP (`MD04`/`CS01`), and MM-QM workflows—projecting MIRO invoice blocks down from 14% to under 1.5%, a 45% cut in PO cycle time, and 4.1% direct cost savings (`139,000` INR vs `145,000` INR).

### 10. [Vendor Selection & Evaluation Framework (Week 3)](./Week3_Vendor_Evaluation.docx)
- **Qualification & Onboarding:** Built a structured supplier screening checklist (legal identity, GST, bank details, duplicate check, and capacity) before onboarding vendors in `BP` (`FLVN00`/`FLVN01`), `ME11`, `ME01`, and `MEQ1`.
- **100-Point Weighted Scorecard:** Evaluated Pune Tech Solutions (`2000000925`), Bharat Electronics (`2000000924`), and a hypothetical third bidder (Apex Components Hub) on Total Landed Cost (40 pts), Delivery & OTIF (25 pts), Quality (20 pts), and Risk/Stability (15 pts) via `ME41`, `ME47`, and `ME49` (`PB00`, `RA00`, `FRA1`).
- **Award & Ongoing Governance:** Awarded Rank 1 Pune Tech Solutions (`92.50/100`, `139,000` INR landed cost) with Bharat Electronics (`90.09/100`) retained as backup on `ME01`, tied to quarterly re-scoring, weekly `ME2L` delivery tracking, and `MRBR`/`FBL1N` reviews.

### 11. [End-to-End Procurement Execution & Simulation (Week 4)](./Week4_Procurement_Execution.docx)
- **PR, Release & Sourcing Flow:** Simulated demand planning in `MD04` (MRP `PD`, lot size `EX`, 7-day lead time), PR creation (`ME51N` — `4000000198`), sequential Release Strategy `70` (`Q1` → `Q2` → `Q3` in `ME54N`), and RFQ bidding/comparison (`ME41`, `ME47`, `ME49` — quotes `8500000180` & `8500000181`).
- **PO, Goods Receipt & Invoice Match:** Executed PO creation and release (`ME21N`/`ME29N` — `4600003391`), Goods Receipt (`MIGO` `101` — doc `5000004110`, FI doc `5000000136`: Dr `BSX` / Cr `WRX`), three-way match (`MIRO` `5105601050` / `MRBR`), and outgoing payment (`F-53` — `136,220` INR after 2% discount via `SBIN`, cleared in `FBL1N`).
- **Troubleshooting Playbook:** Documented root causes and standard SAP resolutions for missing releases, source list violations, expired `ME11` prices, closed posting periods (`MMPV`/`OB52`), unextended storage locations (`MMSC`), and `MIRO`/`MRBR` blocks.

### 12. [Procurement Performance Analysis & Continuous Improvement (Week 5)](./Week5_Performance_Analysis.docx)
- **KPI Framework & Benchmarking:** Defined six SAP MM KPIs with standard T-code sources—Cost Savings (`ME49`/`ME1L`), OTIF (`ME2L`/`ME2N`), PR-to-PO Cycle Time (`ME5A`), First-Pass Match Rate (`MIRO`/`MRBR`/`MIR4`), Maverick Spend (`ME01`/`ME11`), and Stock Availability (`MD04`/`MMBE`/`MB52`).
- **Bottleneck & Root-Cause Diagnosis:** Mapped a two-quarter hypothetical baseline across master data hygiene, process friction, and visibility gaps (6.5-day PR-to-PO cycle, 18% `MRBR` blocks, 84% OTIF, and 11% off-contract spend).
- **90-Day Improvement Plan:** Designed a three-phase rollout covering master data cleanup (`ME11`/`ME01`/`MEQ1`), automation (`ME59N`, `ME91F`, tolerance tuning), and payment/KPI governance (`F-110`, exception dashboards)—targeting a 72% faster PR-to-PO cycle (1.8 days), 98% first-pass match, 97% OTIF, and 5.2% annualised savings.

---

## Connect With Me
- **Email:** anishandhyal@gmail.com
- **LinkedIn:** [linkedin.com/in/anish-andhyal-](https://www.linkedin.com/in/anish-andhyal-/)
- **Availability:** Open to entry-level SAP MM / Procurement / ERP roles across Maharashtra
