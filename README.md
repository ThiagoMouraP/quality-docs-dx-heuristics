[English](./README.md) | [Português](./README.pt-br.md)

# Evaluation Heuristics for Software Technical Documentation with a Focus on Developer Experience (DX)

This repository presents the **evaluation heuristics** — the **artifact** developed through **Design Science Research (DSR)** in a Master's thesis focused on software technical documentation quality from a **Developer Experience (DX)** perspective — along with an **operational assessment spreadsheet** (available in English and Portuguese) to facilitate its practical application.

📄 **Full Research Paper (DOI):** [https://doi.org/10.13140/RG.2.2.23631.52644](https://doi.org/10.13140/RG.2.2.23631.52644)  
📊 **Assessment Spreadsheet (English):** [Download `quality-documentation-heuristics-spreadsheet.xlsx`](./quality-documentation-heuristics-spreadsheet.xlsx)  
📊 **Planilha de Avaliação (Português):** [Baixar `planilha-heuristicas-qualidade-documentacao.xlsx`](./planilha-heuristicas-qualidade-documentacao.xlsx)

---

## About the Artifact
Technical documentation is one of the primary touchpoints in a developer's journey. Guided by the **DSR** approach, this research proposed and evaluated an artifact consisting of **12 practical evaluation heuristics (`DOCH1`–`DOCH12`)** and **93 checklist criteria**, operationalized through an automated spreadsheet. The instrument was designed to diagnose bottlenecks, measure compliance, and guide continuous improvements across API, SDK, library, and software system documentation.

### Target Audience
- **Engineering Teams & Technical Writers:** To audit, benchmark, and evolve existing technical documentation.
- **Product Leaders & Developer Relations (DevRel):** To reduce onboarding friction and improve overall DX.
- **Researchers & Students:** As a methodological artifact and evaluation instrument for empirical studies in Software Engineering, Human-Computer Interaction (HCI), and DSR.

---

## Heuristics Overview (`DOCH1`–`DOCH12`)

The artifact structures technical documentation quality across **12 heuristics** categorized by priority (**Critical** or **Important**) and mapped to specific quality factors:

| ID | Heuristic | Priority | Quality Factor | Criteria |
| :--- | :--- | :--- | :--- | :---: |
| **DOCH1** | Make information easy to understand. | Critical | Readability - Clarity | 5 |
| **DOCH2** | Avoid lengthy explanations and focus on the essentials. | Critical | Readability - Conciseness | 4 |
| **DOCH3** | Deliver the complete onboarding and support journey. | Critical | Completeness | 8 |
| **DOCH4** | Deliver the complete technical and conceptual reference. | Critical | Completeness | 8 |
| **DOCH5** | Eliminate jargon and speak the developer's language. | Critical | Understandability | 9 |
| **DOCH6** | Illustrate with code examples and real-world scenarios. | Critical | Code examples and Support many scenarios | 11 |
| **DOCH7** | Keep the text in sync with code evolution. | Critical | Up-to-date and Traceability | 9 |
| **DOCH8** | Eliminate access barriers and facilitate usage. | Critical | Accessibility, Usability, Ease of Use, and Format | 9 |
| **DOCH9** | Structure the content and provide efficient search features. | Critical | Organization and Findability | 12 |
| **DOCH10** | Enrich learning with visual and interactive resources. | Important | Graphical and Multimedia Support | 5 |
| **DOCH11** | Be thorough and focus on real developer needs. | Critical | Preciseness, Effectiveness, Relevance of content, and Usefulness | 8 |
| **DOCH12** | Maintain consistency of style. | Important | Consistency | 5 |

---

## How to Use the Operational Spreadsheet
1. Download the `.xlsx` file in your preferred language (`quality-documentation-heuristics-spreadsheet.xlsx` for English or `planilha-heuristicas-qualidade-documentacao.xlsx` for Portuguese).
2. Open the **`Evaluation_Checklist`** tab and select the target technical documentation for evaluation (e.g., quickstart guide, API reference, SDK docs, or tutorial).
3. For each of the **93 checklist items** (`Mandatory`, `Mandatory*`, `Desirable`, or `For API`), select the compliance status from the dropdown menu:
   - **`Yes`** (`1.0` point) — Fully met
   - **`Partially`** (`0.5` points) — Partially met
   - **`No`** (`0.0` points) — Not met
   - **`N/A`** — Not applicable to the evaluated documentation
4. Open the **`Dashboard`** tab to inspect the automated diagnostic results:
   - **Essential Compliance:** Percentage of mandatory items met and overall **Maturity Status** (`Unacceptable`, `Acceptable with Restrictions`, or `Approved`).
   - **Overall Compliance:** Total applicable items, overall score, and heuristic-by-heuristic compliance breakdown (`DOCH1`–`DOCH12`).

---

## How to Cite This Work
If you use this artifact, the heuristics, or the operational spreadsheet in academic papers, technical reports, or industry projects, please cite:

> **PARRACHO, Thiago**. *Evaluation Heuristics for Software Technical Documentation with a Focus on Developer Experience*. Master's Thesis — Federal University of the State of Rio de Janeiro (UNIRIO), 2026. DOI: `10.13140/RG.2.2.23631.52644`. Available at: https://doi.org/10.13140/RG.2.2.23631.52644
