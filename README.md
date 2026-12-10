# Hospital Strategic Investment Decision

**Repository name:** `hospital-strategic-investment-decision`

**Description:** Strategic evaluation toolkit for a 400-bed multispecialty hospital comparing ICU expansion, an AI-powered appointment and patient management system, and an advanced diagnostic imaging centre. Includes a board-level report, editable weighted decision matrix, assumptions register, data checklist, implementation roadmap and KPI tracker.

## Project overview

This project provides a structured strategic-management framework for a 400-bed multispecialty hospital with limited investment resources. It compares three potential investments:

- **Option A:** Expand existing ICU capacity.
- **Option B:** Introduce an AI-powered hospital appointment and patient management system.
- **Option C:** Establish a new advanced diagnostic imaging centre.

The hospital's stated objectives are to improve revenue generation, operational efficiency, patient satisfaction, clinical quality and long-term financial sustainability.

## Repository contents

| File | Purpose |
|---|---|
| `README.md` | Project overview, method and usage instructions |
| `Hospital_Investment_Decision_Datasheet.xlsx` | Editable weighted decision matrix, assumptions register, data checklist, roadmap and KPI tracker |
| `Hospital_Investment_Strategic_Analysis_Board_Report.docx` | Board-level strategic analysis and decision brief |

## Methodology

The analysis uses a transparent, staged decision process rather than presenting hidden internal reasoning:

1. Define strategic objectives.
2. Identify benefits, risks and dependencies for each option.
3. Assess financial feasibility, operational readiness, patient impact and implementation complexity.
4. Apply an editable weighted decision matrix.
5. Record assumptions, evidence gaps and information required.
6. Make a conditional recommendation only when evidence supports it.
7. Plan phased implementation and governance.
8. Track financial, operational, clinical-quality and patient-experience KPIs.

### Weighted decision matrix

The workbook starts with proposed criterion weights that total 100%. These are **governance starting points, not measured facts**. The board or investment committee should approve or amend them.

Each option is scored from 1 to 5:

- 1 = materially weak / high concern
- 2 = below expectation
- 3 = acceptable subject to mitigation
- 4 = strong
- 5 = very strong

The weighted total is calculated as:

`SUMPRODUCT(criterion weights, option scores) / 5`

The result is expressed as a percentage of the maximum possible score. Scores should be entered only after evidence has been collected. The workbook intentionally leaves option scores blank.

## Important evidence and decision safeguards

- No investment costs, revenue forecasts, savings, utilization rates or clinical outcomes have been invented.
- A high weighted score does not replace mandatory clinical safety, regulatory, cybersecurity, privacy or financial approval.
- Missing information is listed in the workbook's **Data Checklist** and **Assumptions Register**.
- The recommended next step is an evidence-gathering and business-case phase, not an unsupported final selection.
- For the AI system, assess data governance, interoperability, cybersecurity, human oversight, vendor lock-in and downtime arrangements.
- For ICU expansion, assess staffed-bed availability, intensivist and nursing workforce, occupancy, case mix, equipment and referral demand.
- For the imaging centre, assess modality demand, existing utilization, radiologist availability, service contracts, regulatory requirements and referral economics.

## How to use the Excel datasheet

1. Open `Hospital_Investment_Decision_Datasheet.xlsx`.
2. Review and approve the proposed weights on **Decision Matrix**.
3. Enter evidence-based scores (1–5) for Options A, B and C.
4. Add supporting evidence and score rationale in the rationale columns.
5. Complete the **Assumptions Register** and **Data Checklist**.
6. Use **Roadmap** to assign owners and dates after the board approves a direction.
7. Populate **KPI Tracker** with the hospital's baseline, approved target, reporting frequency and accountable owner.
8. Review the calculated weighted scores alongside risks and mandatory approval gates.

## Suggested GitHub setup

- Repository name: `hospital-strategic-investment-decision`
- Visibility: choose public or private according to your course/institution's requirements.
- Add the Word report and Excel datasheet to the repository.
- Rename this file to `README.md` when uploading to GitHub.
- Do not upload identifiable patient data, confidential hospital records or proprietary financial information.

## Disclaimer

This is an educational strategic-management template, not a clinical directive, audited financial model or substitute for a hospital-specific feasibility study. Final investment approval should be based on validated local data, professional review and the hospital's governance process.
