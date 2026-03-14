# Project 1: Joint Replacement Analytics — Surgical Wait Time & Implant Outcome Monitoring

**Author:** Nicholas Steven | github.com/nicholasstevenr
**Tools:** Python · NumPy · Matplotlib · SPC (XmR + p-chart)
**Domain:** Medical Device · Orthopaedic Outcomes · Surgical Quality Analytics

---

## Business Context

Johnson & Johnson MedTech Canada's DePuy Synthes orthopaedic portfolio — including hip, knee, and shoulder replacement systems — serves hospitals across Canada where elective joint replacement surgery is one of the highest-volume, highest-cost orthopaedic procedures. Wait time from referral to surgery is the primary access metric and a key performance indicator for provincial health systems, hospital boards, and surgical programme planners. Implant complication rates within 90 days — encompassing wound complications, periprosthetic infection, and early mechanical failure — are the primary safety and outcomes metric, directly linked to readmission, revision surgery risk, and Health Technology Assessment (HTA) submissions.

Both metrics experienced significant and non-random disruption during the COVID-19 pandemic and the subsequent elective surgery backlog recovery, requiring statistical process control to separate assignable events from baseline variation.

---

## Analytic Approach

**Chart 1 — Joint Replacement Wait Time XmR (X-bar = 84.4 days):**
Referral-to-surgery wait time data aggregated from hospital surgical booking systems (WTIS/CIHI) and DePuy Synthes hospital account records across 24 months. XmR control limits from MR-bar / 1.128. Three OOC signals:

- **M5 (above UCL):** COVID-19 elective surgery suspension — Ontario and other provinces mandated a complete halt to non-urgent elective procedures in March 2020, causing a dramatic accumulation of the joint replacement waitlist. Average wait time surged 58 days above the pre-pandemic baseline as new referrals continued accumulating with no surgical throughput.
- **M14 (below LCL):** DePuy Synthes Surgical Recovery Programme combined with OR efficiency improvements — a structured surgical volume recovery initiative co-designed with hospital partners, incorporating OR scheduling optimisation, extended operating hours, and enhanced pre-operative patient preparation protocols, drove wait times 30 days below the stable baseline as the backlog was systematically cleared.
- **M22 (above UCL):** Respiratory surge OR reallocation — during a major respiratory illness surge (RSV/influenza/COVID co-circulation), hospitals reallocated OR time and anaesthesia resources to urgent respiratory and medical cases, again interrupting elective joint replacement scheduling and extending wait times to near-COVID-peak levels.

**Chart 2 — Implant Complication Rate p-Chart (p-bar = 4.2%, n = 800/month):**
Complication rate defined as proportion of implanted patients experiencing a documented 90-day complication (wound, infection, or mechanical) requiring clinical intervention, captured through hospital adverse event reporting and DePuy Synthes post-market surveillance systems. Binomial limits applied. Three OOC signals:

- **M6 (above UCL):** COVID-19 patient deconditioning and comorbidity backlog — patients who waited extended periods had increased frailty, reduced pre-operative functional status, and elevated comorbidity burden, driving a higher complication rate in the post-COVID surgical recovery cohort relative to the pre-pandemic stable baseline.
- **M15 (below LCL):** VELYS robotic-assisted joint replacement protocol combined with enhanced recovery pathway — the structured rollout of robotic-assisted implant positioning guidance alongside a standardised enhanced recovery after surgery (ERAS) protocol systematically reduced surgical variability and post-operative complication rates to a new, lower stable level.
- **M23 (above UCL):** New surgeon credentialing cohort — a cohort of orthopaedic surgeons newly credentialed on DePuy Synthes implant systems, completing their initial supervised case volumes, generated a transient elevation in early complication rates consistent with the established surgical learning curve before reaching stable independent performance.

---

## Key Findings

| Event | Chart | Direction | Magnitude |
|---|---|---|---|
| COVID-19 elective suspension + backlog | XmR | +above UCL | +58.0d |
| Surgical Recovery Programme + OR efficiency | XmR | -below LCL | -30.2d |
| Respiratory surge OR reallocation | XmR | +above UCL | +44.4d |
| COVID deconditioning + comorbidity backlog | p-chart | +above UCL | +3.0pp |
| VELYS robotic protocol + ERAS | p-chart | -below LCL | -2.4pp |
| Surgeon credentialing cohort | p-chart | +above UCL | +2.6pp |

The VELYS robotic protocol signal (-2.4pp below LCL) provides a statistically validated outcome improvement narrative for J&J MedTech HTA submissions and hospital value-based procurement discussions.

---

## Relevance to J&J MedTech Canada

This SPC framework supports J&J MedTech's medical affairs, outcomes research, and health economics functions: VELYS robotic system clinical evidence generation, DePuy Synthes post-market surveillance quality monitoring, hospital account outcomes reporting, CADTH HTA submission support, and provincial surgical programme planning partnerships. The methodology is directly applicable to CIHI WTIS, provincial surgical registries, and hospital-level OR utilisation dashboards.
