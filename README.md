# SAP S/4HANA Materials Management (MM) Portfolio

Hands-on SAP S/4HANA (Client 400) execution walkthroughs covering end-to-end **Procure-to-Pay (P2P)** and **Subcontracting** procurement cycles, master data governance, inventory movements, and MM-FI integration.

- **Candidate:** Anish Andhyal | B.Tech CSE (2025) | Pune, Maharashtra
- **Focus Areas:** SAP S/4HANA MM End-User, Procurement & Sourcing, Master Data Governance, Inventory & Stock Reconciliation

## Projects

### 1. End-to-End Procure-to-Pay (P2P) Cycle Execution
- **Master Data & Sourcing:** `MM01`, `BP` (`FLVN00` / `FLVN01`), `ME11`, `ME01`, `MD04`
- **Procurement & Goods Receipt:** `ME51N`, `ME54N`, `ME41` / `ME47` / `ME49`, `ME21N` (`PB00`, `RA00`, `FRA1`), `MIGO` (Movement Type `101`)
- **Invoice & Accounting:** `MIRO`, `MRBR`, `F-53`, `FBL1N`, MM-FI integration (`BSX`, `WRX`, `FR2`)

### 2. Subcontracting Procurement Cycle & Component Stock Reconciliation
- **Master Data & BOM:** `MM01` (`ROH` & `FERT` Material `230000000889`, Valuation Class `7920`, Special Procurement `30`), `BP` Vendor (`2000000995` / Kawasaki), `ME11` (Category `L`, Info Record `66009586`), `CS01` (Usage `1`, Item Category `L`)
- **Procurement & Stock Movements:** `ME51N` (PR `9000000638`, Category `L`), `ME21N` (Subcontracting PO `7000000040`, Category `L`), `MB52`, `MIGO` (Movement Type `541` transfer posting `4900002180` & Movement Type `101` + `543` goods receipt/component consumption `5000004236`)
