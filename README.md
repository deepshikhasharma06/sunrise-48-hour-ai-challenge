
# Sunrise Multispeciality Hospital – AI Research & Decision Support Project

**Project:** AI Applications in Healthcare Management  
**Organisation:** Sunrise Multispeciality Hospital  
**Prepared for:** Dr. Kavita Bedi, Chief Executive Officer  
**Author:** ATHRV ARORA  
**Year:** 2026

---

## 1. Project Overview

This project explores how Artificial Intelligence can support healthcare management decisions at Sunrise Multispeciality Hospital.

It covers four missions involving AI research verification, patient communication, complaint classification, and financial decision-making for a proposed dialysis unit.

## 2. Project Objectives

- Compare ChatGPT, Google Gemini and Claude.
- Verify AI-generated healthcare research references.
- Improve patient communication using prompt engineering.
- Classify patient complaints using zero-shot and few-shot prompting.
- Evaluate the financial feasibility of a ten-machine dialysis unit.
- Understand government healthcare schemes.
- Identify AI limitations and the importance of human supervision.

## 3. Project Structure

| File | Description |
|---|---|
| `AI_Diary.xlsx` | Mission-wise AI diary, comparisons, research verification and financial model. |
| `Sunrise_CEO_Note_Professional_One_Page.pdf` | CEO decision brief with financial analysis and final recommendation. |
| `README.md` | Project documentation. |

## 4. Mission-wise Details

### Mission 1 – Research Verification

**Objective:** Identify two published Indian studies on dialysis patient outcomes.

AI tools compared:
- ChatGPT
- Google Gemini
- Claude

**Key learning:** AI-generated references must be checked against trusted academic sources. Online-first publication dates should not be confused with final journal issue years.

### Mission 2 – Patient Communication

**Objective:** Prepare pre-surgery fasting instructions for patients in English, Punjabi and Hindi.

Methods compared:
- Zero-shot prompting
- Strong R-T-C-F-C prompting

**Key learning:** Structured prompts improve clarity and usability. Final medical instructions must be approved by the anaesthesia team or treating doctor.

### Mission 3 – Patient Complaint Classification

**Objective:** Classify ten patient complaints into five categories.

Categories:
1. Billing
2. Waiting time
3. Staff behaviour
4. Cleanliness
5. Clinical care

**Results:**

| Method | Correct classifications | Accuracy |
|---|---:|---:|
| Zero-shot prompting | 8/10 | 80% |
| Few-shot prompting | 10/10 | 100% |

**Key learning:** Providing examples improves classification consistency. Human review is still necessary for ambiguous complaints.

### Mission 4 – Dialysis Investment Decision

**Objective:** Evaluate whether Sunrise Hospital should invest in a ten-machine dialysis unit.

**Financial assumptions:**

| Parameter | Value |
|---|---:|
| Machines | 10 |
| Sessions per machine per day | 3 |
| Working days per month | 26 |
| Monthly capacity | 780 sessions |
| Collection per session | ₹2,500 |
| Variable costs | 45% of revenue |
| Fixed monthly costs | ₹6,00,000 |
| Initial setup investment | ₹1.5 crore |

**Financial results:**

| Financial measure | 70% occupancy | 55% occupancy |
|---|---:|---:|
| Monthly sessions | 546 | 429 |
| Monthly revenue | ₹13,65,000 | ₹10,72,500 |
| Variable costs | ₹6,14,250 | ₹4,82,625 |
| Fixed costs | ₹6,00,000 | ₹6,00,000 |
| Operating result | ₹1,50,750 profit | ₹10,125 loss |

**Important findings:**
- Break-even occupancy is approximately 56%.
- Simple payback at 70% occupancy is approximately 8.3 years.
- At 55% occupancy, the unit operates at a monthly loss.
- Nearby free dialysis services may affect patient demand.

### 5. Final Recommendation

**GO WITH CONDITIONS**

Sunrise Hospital should proceed only after:

- Validating local patient demand.
- Confirming realistic monthly occupancy.
- Verifying PM-JAY reimbursement eligibility and rates.
- Obtaining written vendor quotations.
- Evaluating nearby dialysis competition.
- Confirming staffing, consumables and maintenance costs.

If realistic occupancy remains around 55%, the recommendation should change to NO-GO under the current financial assumptions.

## 6. Tools and Technologies

- ChatGPT
- Google Gemini
- Claude
- Microsoft Excel
- AI prompt engineering
- Financial modelling
- Healthcare research verification
- Government healthcare scheme research

## 7. Responsible AI Usage

This project demonstrates that AI should be treated as a decision-support tool rather than an independent decision-maker.

Important principles:
- Verify research citations.
- Cross-check financial calculations.
- Avoid unsupported medical advice.
- Maintain human supervision.
- Distinguish assumptions from verified facts.
- Use official sources for government scheme information.

## 8. Repository Structure

```text
Sunrise-Multispeciality-Hospital/
│
├── AI_Diary.xlsx
├── Sunrise_CEO_Note_Professional_One_Page.pdf
└── README.md
```

## 9. Project Conclusion

AI can improve healthcare research, communication, complaint management and financial analysis. However, reliable hospital decisions require human verification, accurate data and evidence-based evaluation.
