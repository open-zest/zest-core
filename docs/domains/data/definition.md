# EU Mandates & End-to-End Data Definitions

European intermodal freight does not suffer from a lack of digital data definitions. Mature, standardized schemas and EU statutory mandates already define every payload required to originate, ship, clear customs, move by rail/barge/road, and financially settle a containerized consignment end-to-end.

The architectural reality is that **the schemas already exist**—most derived from or aligned with the **UN/CEFACT Multi-Modal Transport Reference Data Model (MMT-RDM)**—while operational friction persists only because those definitions are filed sequentially in mode-specific silos rather than bound upstream.

---

## End-to-End Schema & Mandate Inventory (4 Stages)

*(Note: Statutory enforcement windows below reflect current EU implementation schedules, including July 2027 B2A acceptance under Regulation (EU) 2020/1056.)*

### Stage 1 — Title, Commercial & Origin Equipment
Defines cargo ownership, commercial terms, and physical unit identity before vessel loading.

| Domain | Standard / Mandate | Data Schema & Payload Definition |
|---|---|---|
| **Equipment Identity** | **ISO 6346 / BIC & SMDG** | Container owner/serial prefix, size-type codes, terminal facilities, and liner stowage (`BAPLIE` / `MOVINS` / `COPRAR`). |
| **Maritime Title & Booking** | **DCSA (Booking 2.0 / eBL 3.0)** & **FIATA eFBL** | JSON/REST schemas for shipping instructions, Master/House Bill of Lading (`MBL`/`HBL`), and negotiable multimodal transport bills. |
| **Transferable Digital Title** | **UNCITRAL MLETR** & **e-COO** | Legal and data-integrity equivalence for electronic transferable records and digital Certificates of Origin (`VGM` / `DGD` for safety and hazmat). |

### Stage 2 — Pre-Arrival Customs & Maritime Port Gating
Defines security risk, maritime single-window entry, and customs release into or through the EU customs territory.

| Domain | Standard / Mandate | Data Schema & Payload Definition |
|---|---|---|
| **Pre-Loading & Entry Security** | **EU ICS2 (UCC)** | Entry Summary Declaration (`ENS`) house- and master-level cargo, HS6+, and party identifiers filed prior to loading/arrival. |
| **Maritime Port Call** | **EMSWe (Reg. 2019/1239)** & **Port PCS** | Harmonized European Maritime Single Window dataset (`IMO FAL` alignment) feeding Port Community Systems (e.g., Portbase) and Temporary Storage Declarations (`TSD`). |
| **Customs Transit & Import** | **UCC Data Model (EUCDM)** & **NCTS Phase 5/6** | XML/IE message schemas generating the Movement Reference Number (`MRN`) for `T1`/`T2` external/internal transit bonds or free-circulation release. |

### Stage 3 — Inland Corridor (Rail, Barge & Road)
Defines mode-specific consignment contracts, rail consist telematics, infrastructure parameters, and B2A regulatory inspection access.

| Domain | Standard / Mandate | Data Schema & Payload Definition |
|---|---|---|
| **B2A Regulatory Backbone** | **EU eFTI (Reg. 2020/1056 & 2024/2024)** | Common Data Set and national subsets (`FTI004` Registry of Identifiers) accessible via Unique Identification Link (`UIL`) across certified eFTI Gates. |
| **Rail Freight & Infrastructure** | **TAF-TSI (Reg. 1305/2014)**, **COTIF e-CIM** & **ERA RINF** | XML/common-interface train composition, wagon consignment notes (`CIM`), path allocation, and Register of Infrastructure route/siding constraints. |
| **Road & Inland Waterway** | **e-CMR (UN Protocol)** & **CMNI / RIS** | Electronic road consignment notes and Rhine/Danube inland waterway transport and River Information Services schemas. |
| **Semantic Cross-Walk** | **UN/CEFACT MMT-RDM** | Overarching core-component dictionary mapping maritime, rail (`CIM`), road (`CMR`), and `eFTI` data elements onto a shared semantic model. |

### Stage 4 — Delivery Attestation & Instant Financial Settlement
Defines custody handover proof, tax-compliant e-invoicing, and automated banking settlement.

| Domain | Standard / Mandate | Data Schema & Payload Definition |
|---|---|---|
| **Identity & Verifiable Proof** | **eIDAS 2.0 (Reg. 2024/1183)** | Qualified electronic signatures, organizational wallets/seals, and timestamped delivery attestations (Verified Trade Events / `ePOD`). |
| **Structured e-Invoicing** | **EN 16931**, **Peppol BIS 3.0** & **EU ViDA** | Semantic European e-invoice data model (UBL / CII XML) linking commercial invoice lines to transport/delivery references for VAT in the Digital Age compliance. |
| **Payment & Working Capital** | **ISO 20022** & **SEPA Instant (Reg. 2024/886)** | XML financial messaging (`pain` / `pacs` / `camt`) executing sub-10-second euro credit transfers or supply-chain finance release upon verified milestone closure. |

---

## Architectural Takeaway for Project Open ZeST

Because every functional layer above already possesses an established schema and legal mandate, **Project Open ZeST introduces zero competing transport documents**. Instead, `zest-core` treats these standards as fixed building blocks—synchronizing their primary keys (`ISO 6346`, `eBL`, `MRN`, `eFTI UIL`, `TAF-TSI` Train ID, `EN 16931` Invoice ID) at `T-5` pre-arrival so containers move across modes at physical line speed.

---

* **Up:** [Domains Overview](../index.md)
* **Next:** [eCommerce & Consolidated Flows](ecommerce.md)
* **Operational Document Cross-Walk:** [Data Standards Glossary (End-to-End)](../regulatory-admin/data-standards-glossary.md)
* **Seam & Binding Analysis (`FTI004`):** [Continuity, Gaps & Omissions](../regulatory-admin/continuity-gaps-analysis.md)
* **Interactive Cross-Walks:** [eFTI & UN/CEFACT MMT-RDM Matrix](../../exhibits/zest_efti_mmt_rdm_matrix.html) · [VTE & Settlement Schema Matrix](../../exhibits/zest_vte_schema_matrix.html)
