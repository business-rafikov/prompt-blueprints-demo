# Medical

Products with health data, or that support diagnosis, treatment, care or a healthy life. Shared rules: `features/general-rules`, *Regulated areas*. An error can injure people: in doubt, stop and ask.

## Clarify first

**MUST, before the first line of code, decided by the user and recorded in `workflow/decisions`:**

1. **Intended purpose** in one sentence: who uses it, for which patients, for which decision. It decides whether the product is a **medical device**. Texts in the shop, advertising and answers of an AI belong to it too.
2. If it is a device: class, person responsible, quality management, examining body. This takes months or years, and an agent cannot replace it.
3. Role regarding the data: own service, or on behalf of a clinic or practice.
4. Who is medically responsible and checks contents, limits and formulas.

- **NEVER** add a function that calculates a dose, interprets values, names a diagnosis, ranks urgency or recommends treatment without this decision. **Such a function can turn a harmless app into a medical device.**
- A notice "not medical advice" does not change the classification.

## Safety of patients

- Management of risks in the sense of ISO 14971: for each function, what can go wrong, who is harmed, which measure prevents it, which test proves it. Development process by IEC 62304, usability by IEC 62366-1, if the product is a device.
- **The right patient:** name, date of birth and identifier are visible on every page and before every action. Two records open at once must not be confused. Merging two patients can be undone.
- **Values always with unit,** stored and converted by UCUM. **NEVER** guess a unit: glucose in mg/dl and mmol/l differ by the factor 18. Refuse impossible values, question unlikely ones.
- Decimal numbers without doubt: `0.5`, never `.5`; `5`, never `5.0`; "microgram" written out.
- **Missing, unknown, not examined and "none" are four different things.** "No allergies recorded" is not "no allergies".
- Show origin, time and author of each piece of information, and whether it is confirmed or outdated. Reference ranges depend on laboratory, age and sex.
- Critical values and interactions come from a licensed, maintained source with a visible version, not from own lists or a model.
- **Failure is shown clearly:** old or incomplete data is marked as such. There is a way to continue working without the system.
- Warnings are rare and graded, because too many are ignored. Overriding needs a reason.
- Emergencies: the emergency number of the country is visible. The product does not claim to watch over someone if nobody does.

## Data and formats

- **Special category of personal data:** `security/data-protection`. Security: ASVS level 3 (`qa/standards`).
- Exchange with **HL7 FHIR** and the profiles of the country (usually R4; state the version), pictures with DICOM, older systems with HL7 v2. Use ready libraries and official checking tools.
- Codes with system **and version**: ICD-10/ICD-11, SNOMED CT, LOINC, ATC. Check the licence: SNOMED CT depends on the membership of the country.
- Records are corrected by addition: the former version, author and reason remain visible.
- **Rights by treatment, not only by role:** access only to own patients. Emergency access is possible, with reason, notice and later check.
- **Every reading access is recorded,** not only changes, and evaluated regularly. Colleagues, neighbours and famous people are the usual cases of misuse.
- Pictures and documents: remove names from file names and from the data within DICOM files, also text burnt into the picture, before passing them on.
- Notifications, e-mails and lock screens show no health information, not even through the name of the sender.
- **No advertising or analytics services** on pages with health information: the visited address alone reveals something. Several fines arose this way.
- Research and statistics: separate purpose with own permission; small groups are hidden, because rare diseases identify people.

## Artificial intelligence

- `main/ai` applies. In addition: the user decides about every use, a specialist confirms the result **before** it takes effect, with visible sources and uncertainty.
- No entry of patient data into a service without a contract and permission. No free chat about symptoms without a decision about the classification.
- Measure quality separately for age, sex, origin and device. A new version of the model is a change of the product and is examined again.
- **Emergency words** (suicide, chest pain, shortness of breath) lead to a fixed, checked answer with help, not to a generated text.

## Legal aspects

### Everywhere

| Subject | What matters |
|---|---|
| **Medical device** | Nearly every country registers or approves software for diagnosis and treatment. **An approval in one country is not valid in another,** at most it shortens the way |
| **Responsible person in the country** | Often a local company or representative must hold the registration |
| **Health data** | Special protection, medical secrecy also for providers, often storage in the country: `security/data-protection`, *Storage inside the country* |
| **Telemedicine, prescriptions** | Licence of the doctor in the country **of the patient**; certain medicines excluded; signature with special requirements |
| **Advertising** | Promises of healing are forbidden or limited. Prescription medicines are not advertised to the public in most countries |
| **App stores** | Additional proof and declaration for health apps |

### Standard cases by region

| Region | Medical device | Data and services |
|---|---|---|
| **USA** | FDA. New guidelines since January 2026 for decision support and general wellness widen the area without supervision, **but only within exact conditions**. Cybersecurity of devices: section 524B | HIPAA for doctors, clinics, insurers **and their service providers** (contract *BAA*). Apps outside of it: *Health Breach Notification Rule* of the FTC and state laws (Washington: *My Health My Data*). Records and signatures for the FDA: 21 CFR Part 11. Doctors have licences by state |
| **EU** | MDR 2017/745. **Rule 11:** software that supports decisions on diagnosis or treatment is usually at least class IIa and needs a notified body. In vitro: IVDR 2017/746. Guideline MDCG 2019-11 Rev. 1. With AI in addition the AI Act | GDPR Article 9, almost always an impact assessment. Countries demand more, for example certified hosting (France: HDS; Germany: C5 for cloud services). Germany: DiGA for apps paid by health insurance |
| **India** | Medical Devices Rules 2017, authority CDSCO, classes A to D; guideline for software since July 2026 | Telemedicine guidelines of 2020 with lists of medicines. Health records by the national system ABDM, with consent. **Forbidden: telling or revealing the sex of an unborn child** |
| **China** | NMPA, classes I to III, representative in the country, often clinical data from China | Diagnosis online only through licensed clinics, usually not for the first visit; **AI may not issue prescriptions**. Health data stored in the country; own law for human genetic data |
| **Middle East** | Saudi Arabia: SFDA, own guidelines for software and AI. UAE: federal authority and the health authorities of the emirates. Israel: ministry of health | UAE: health data usually **not outside the country** (federal law of 2019, with exceptions); duty to connect to the systems of the emirates. Telemedicine with a local licence. Arabic texts |
| **Russia** | Registration by Roszdravnadzor, also for software with AI | Medical secrecy (Law 323-FZ), health data as a special category, storage in the country. Telemedicine only through licensed organizations, with rules on diagnosis at a distance and identification of the patient |
| **Japan** | PMD Act, authority PMDA; software of the lowest risk is excluded; holder of the approval in Japan | Guidelines of the ministries for systems with medical information, also for cloud providers; online treatment by the guideline of the health ministry |
| **South Korea** | MFDS; **own law for digital medical products** since January 2025, guideline for generative AI | Medical records by the Medical Service Act; new rules for treatment at a distance: check the state |
| **Africa** | **Nigeria:** NAFDAC, guideline for software since July 2024. **Kenya:** PPB. **South Africa:** SAHPRA, licence for the company; registration of single products not yet called up. **Egypt:** EDA | Kenya: own law on digital health (2023). Often no reliable network, shared telephones and several languages: plan use without a network and protection on the device |

Other countries, for example the United Kingdom (MHRA; for the NHS also DTAC, DCB0129 and DCB0160), Canada, Australia and Brazil, have their own registration.

### Upcoming changes

| From | Change |
|---|---|
| **26 March 2027** | EU: beginning of the application of the *European Health Data Space* (Regulation 2025/327); important implementing acts due |
| **July 2027 (planned)** | USA: decision about the stricter HIPAA Security Rule with obligatory encryption and second factor. **Still a proposal:** build this way anyway |
| **2 August 2028** | EU: duties of the AI Act for high-risk systems in medical devices (postponed by one year) |
| **26 March 2029** | EU: exchange of patient summaries and prescriptions, duties for systems with patient records, use for research |
| **26 March 2031** | EU: also laboratory results, pictures and discharge reports |
| **Open** | EU: reform of MDR and IVDR, discussed since December 2025. Do not plan with expected relief |

## Tests

- Every formula and limit against cases that a specialist confirmed, with the limits themselves and other units.
- Confusion of patients, missing values, old values, failure of an interface, double delivery of a result.
- Only synthetic patients (`data/synthetic-datasets`). Real findings are not made usable by removing the name.
- Tests with real users in a realistic situation, under time pressure.
- Each requirement, risk, measure and test are linked, so that a gap is visible.
