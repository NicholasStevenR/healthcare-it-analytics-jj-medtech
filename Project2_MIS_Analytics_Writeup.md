# Project 2: MIS Analytics — Minimally Invasive Surgery Adoption & Surgical Site Infection Monitoring

**Author:** Nicholas Steven | github.com/nicholasstevenr
**Tools:** Python · NumPy · Matplotlib · SPC (XmR + p-chart)
**Domain:** Medical Device · Surgical Innovation · Patient Safety Analytics

---

## Business Context

Johnson & Johnson MedTech Canada's Ethicon surgical portfolio — including ENSEAL X1 advanced energy devices, ECHELON stapling systems, and STRATAFIX antibacterial sutures — is most clinically impactful in minimally invasive surgical (MIS) environments. Adoption of MIS approaches (laparoscopic and robotic-assisted techniques) is both a clinical quality indicator and a commercial leading indicator for Ethicon device utilisation.

Surgical site infection (SSI) rate — the proportion of surgical patients developing a documented SSI within 30 days — is a nationally reported patient safety metric (CJRR, CIHI), a key outcome in Ethicon's value proposition for antibacterial suture technology, and a payer priority for bundled payment and pay-for-performance programmes. Monitoring both MIS adoption and SSI rates with statistical rigour enables J&J MedTech Canada to build an evidence-based market access and health economics narrative.

---

## Analytic Approach

**Chart 1 — MIS Adoption Rate XmR (X-bar = 58.4%):**
Monthly MIS adoption rates derived from OR booking records and case type classification across J&J MedTech hospital accounts. XmR control limits from MR-bar / 1.128 sigma estimation across 24 months. Three OOC signals:

- **M5 (below LCL):** COVID-19 open surgery conversion preference and OR aerosol risk — early pandemic infection control guidance recommended avoidance of laparoscopic procedures in suspected or confirmed COVID-positive patients due to aerosolisation concerns from insufflation, leading surgeons to convert to open approaches. MIS adoption declined sharply below the lower control limit during the initial COVID wave.
- **M14 (above UCL):** Ethicon MIS training programme combined with ENSEAL X1 advanced energy adoption — a structured surgical education programme supporting laparoscopic technique skill development across general surgery, gynecology, and urology, paired with ENSEAL X1 vessel sealing device adoption that enabled more complex MIS cases, drove adoption above the upper control limit for the first time.
- **M22 (below LCL):** Laparoscopic equipment supply chain disruption — a global medical device supply chain disruption (laparoscopic tower components and single-use instrument shortage) forced several hospital accounts to convert planned MIS cases to open procedures, temporarily depressing adoption rates again below the lower control limit.

**Chart 2 — Surgical Site Infection Rate p-Chart (p-bar = 2.4%, n = 1,000/month):**
SSI rate defined per NHSN/CJRR criteria: documented superficial, deep, or organ/space SSI within 30 days of index surgical procedure, captured via hospital infection control surveillance. Binomial limits applied at n = 1,000 cases/month. Three OOC signals:

- **M6 (above UCL):** COVID-19 PPE protocol gap and wound care supply shortage — disruption to standard surgical wound care supply chains (dressing products, wound closure devices) combined with gaps in post-operative wound management follow-up during the pandemic first wave elevated SSI rates significantly above the upper control limit.
- **M15 (below LCL):** Ethicon STRATAFIX antibacterial (triclosan-coated) suture and surgical care bundle — a systematic initiative introducing STRATAFIX PDS Plus antibacterial suture across fascial and subcutaneous closure steps, combined with a comprehensive surgical site care bundle (pre-operative decolonisation, appropriate antibiotic prophylaxis timing, optimised wound dressing), drove SSI rates to a new, lower stable level below the lower control limit.
- **M23 (above UCL):** New facility surgical onboarding volume surge — the rapid addition of several community hospital surgical sites to J&J MedTech's account base, combined with those facilities' increasing surgical volumes during the backlog recovery, introduced a transient SSI elevation associated with new-facility standardisation of surgical safety protocols before reaching the programme-wide baseline.

---

## Key Findings

| Event | Chart | Direction | Magnitude |
|---|---|---|---|
| COVID-19 open surgery conversion + aerosol risk | XmR | -below LCL | -14.2pp |
| Ethicon MIS training + ENSEAL X1 adoption | XmR | +above UCL | +14.4pp |
| Laparoscopic equipment supply chain shortage | XmR | -below LCL | -11.6pp |
| COVID PPE gap + wound supply shortage | p-chart | +above UCL | +2.4pp |
| STRATAFIX antibacterial suture + care bundle | p-chart | -below LCL | -1.2pp |
| New facility surgical onboarding surge | p-chart | +above UCL | +2.0pp |

The STRATAFIX SSI reduction signal (-1.2pp below LCL at n = 1,000/month) provides statistically validated real-world evidence for J&J MedTech's health economics case for antibacterial suture adoption, supporting bundled payment negotiations and hospital formulary submissions.

---

## Relevance to J&J MedTech Canada

This analytics framework supports Ethicon's medical affairs, clinical education, and outcomes research teams: MIS training programme effectiveness measurement, STRATAFIX SSI outcomes evidence generation, hospital infection control partnership reporting, CADTH HTA evidence support, and provincial surgical quality improvement programme engagement. The dual-chart design links surgical innovation adoption (MIS rate) directly to patient safety outcomes (SSI rate), creating an integrated value story for hospital C-suite and quality leaders.
