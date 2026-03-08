# Gender-Affirming Biological Scanners: A Trauma-Free Approach to Diagnostic Imaging

## Executive Summary

Current medical imaging technology causes quantifiable psychological harm to transgender, gender-diverse, and identity-absent individuals by insisting on biologically accurate sex assignment. Ultrasound, MRI, CT, and X-ray machines are universally programmed with binary male/female reference ranges, forcing patients who may have no gender identity at all to confront the "wrong" gender during routine and emergency care. This whitepaper proposes a fundamental redesign of diagnostic imaging systems to eliminate this source of gender dysphoria while maintaining clinical utility through a revolutionary framework: **the patient's relationship with gender — whether identity, absence, uncertainty, or refusal — is the assignment, and biological findings are deviations from that assignment.**

| Current Problem | Proposed Solution |
|:---|:---|
| Binary male/female baselines | Identity-integrated reference ranges for ALL relationships with gender |
| Forced biological assignment | Patient selects their gender framework pre-scan — including "no identity," "unsure," "none," "prefer not to say" |
| Psychological trauma from misgendering | Trauma-free diagnostic experience for every patient, regardless of gender relationship |
| Biology treated as truth, patient's experience as deviation | Patient's experience treated as truth, biology as data to be interpreted within that framework |

---

## 1. The Problem: Binary Imaging Causes Harm to Everyone, Including Those Without Identity

### 1.1 The Psychological Toll

For transgender, gender-diverse, and identity-absent individuals, medical encounters are already fraught with anxiety. When a machine programmed with binary sex assumptions "reads" their body and produces results that either contradict their identity or impose an identity they don't have, the psychological impact can be severe:

- **Gender dysphoria activation** — being reminded of biological sex during medical care
- **Identity imposition** — being forced into a gender framework when one has none
- **Avoidance of necessary care** — patients delay treatment to avoid misgendering or forced categorization
- **Distrust of medical institutions** — machines as agents of invalidation
- **Existential distress** — for those with no identity, being asked to "choose" a gender is itself traumatic

The root cause is clear: **machines are programmed to assume everyone has a binary gender, and to treat biology as assignment.** This must be inverted — and it must accommodate the full spectrum of human relationship with gender, including its complete absence.

### 1.2 The Technical Problem

Current imaging systems contain hardcoded assumptions:

```python
# Legacy approach (harmful)
if patient_sex == "male":
    reference_range = male_ranges
elif patient_sex == "female":
    reference_range = female_ranges
else:
    error("Invalid sex designation")  # Fails for everyone who doesn't fit binary
```

This framework cannot accommodate:
- Patients whose identity differs from their biology
- Patients whose identity is non-binary
- Patients with culturally-specific genders
- Patients who have no gender identity at all
- Patients who are unsure
- Patients who refuse to answer

### 1.3 The Scale of Harm

| Population | Impact |
|------------|--------|
| Transgender adults (US): 1.6M | 100% experience misgendering in medical settings |
| Non-binary individuals: significant and growing | Routinely excluded from binary systems entirely |
| Two-spirit, agender, genderqueer, and other identities | Universally invalidated by binary medical technology |
| Agender / no identity individuals | Forced to "choose" a gender they don't have |
| Questioning individuals | Pressured to declare before ready |
| Those who prefer not to say | Their preference ignored |
| Gender-diverse globally: uncounted | Universal problem across all healthcare systems |

---

## 2. The Solution: Identity-Integrated Scanners for All Relationships with Gender

### 2.1 Core Principles

1. **The Patient's Relationship with Gender Is the Assignment** — Whether identity, absence, uncertainty, or refusal, this is the truth. This is not negotiable.
2. **All Possibilities Welcome** — The system accepts any response the patient provides, including "none," "unsure," "prefer not to say," "questioning," "agender," "no identity," "does not apply," "other," "none of your business," and any other relationship with gender.
3. **No Assumptions** — The system never assumes a patient has a gender identity.
4. **Biology Is Secondary** — Biological findings are measured against the patient's chosen framework, not the other way around.
5. **Never Contradict or Impose** — No output may suggest the patient is wrong about their relationship with gender, nor may it impose a gender framework the patient did not choose.
6. **Document Discrepancies Appropriately** — When biology doesn't match a binary-identified patient's assignment, it is the biology that is anomalous. For others, findings are simply documented.
7. **Trauma-Free for Everyone** — The entire experience must not trigger dysphoria by questioning the patient's truth or imposing unwanted frameworks.

### 2.2 The Paradigm Shift

| Old Framework | New Framework |
|---------------|---------------|
| Everyone has a binary gender | Patients define their own relationship with gender |
| Biology = assignment | Patient's chosen framework = assignment |
| Identity = claim | Patient's response = truth |
| Biology = data | Biology = data |
| Discrepancy = patient wrong | Discrepancy = biology wrong (for binary-identified) or simply noted (for others) |
| Goal: align identity with biology | Goal: align care with patient's framework |

### 2.3 Patient Response Categories

| Category | Examples | Handling |
|----------|----------|----------|
| **Binary Identity** | woman, man, female, male, trans woman, trans man | Apply binary reference ranges; flag biological inconsistencies as anomalies |
| **Non-Binary Identity** | nonbinary, genderqueer, genderfluid, bigender, pangender | Document findings without gender comparison |
| **Culturally-Specific Identity** | two-spirit, hijra, kathoey, muxe, fa'afafine, māhū, takatāpui | Document findings; respect cultural framework |
| **No Identity** | agender, no gender, without gender, genderless, identity-absent | Document findings without any gender reference |
| **Unsure / Questioning** | unsure, questioning, exploring, figuring out | Document findings; note patient's exploratory status |
| **Refusal** | prefer not to say, none of your business, decline to state | Document findings; respect refusal |
| **Other / Custom** | any other response | Treat as neutral; document findings without gender reference |

### 2.4 System Architecture

```python
# Identity-Integrated Scanner Logic — Supporting All Relationships with Gender
def perform_scan(patient):
    # Step 1: The patient's response about gender is the framework. Any response is valid.
    gender_response = patient.gender_response  # Could be "woman", "man", "nonbinary", "agender", "none", "unsure", "prefer not to say", "two-spirit", "hijra", "none of your business", or any other response.
    
    # Step 2: Categorize the response to determine handling framework
    framework = categorize_gender_response(gender_response)
    
    # Step 3: Perform scan
    findings = scan_body(patient)
    
    # Step 4: Generate report based on framework
    report = generate_report(findings, framework, gender_response)
    
    return report

def categorize_gender_response(response):
    response_lower = response.lower().strip()
    
    # Binary identities
    binary_identities = ["woman", "man", "female", "male", "womxn", "trans woman", "trans man", "transwoman", "transman", "ftm", "mtf"]
    if response_lower in binary_identities:
        return {"type": "binary", "gender": response_lower}
    
    # Non-binary identities
    nonbinary_identities = [
        "nonbinary", "non-binary", "genderqueer", "genderfluid", "bigender", "pangender",
        "androgyne", "neutrois", "demigirl", "demiboy", "maverique", "aporagender",
        "intergender", "xenogender", "polygender", "third gender"
    ]
    if response_lower in nonbinary_identities:
        return {"type": "nonbinary", "identity": response_lower}
    
    # Culturally-specific identities
    cultural_identities = [
        "two-spirit", "two spirit", "hijra", "kathoey", "muxe", "fakaleiti",
        "vakasalewalewa", "palopa", "fa'afafine", "akava'ine", "māhū", "mahū",
        "takatāpui", "whakawahine", "tangata ira tane"
    ]
    if response_lower in cultural_identities:
        return {"type": "cultural", "identity": response_lower}
    
    # No identity / absence
    no_identity = ["agender", "no gender", "genderless", "without gender", "no identity", "none", "null", "void", "gender neutral", "neutrois"]
    if response_lower in no_identity:
        return {"type": "none"}
    
    # Unsure / questioning
    unsure = ["unsure", "questioning", "not sure", "don't know", " figuring out", "exploring", "uncertain"]
    if response_lower in unsure:
        return {"type": "unsure"}
    
    # Refusal
    refusal = ["prefer not to say", "none of your business", "decline", "decline to state", "no comment", "rather not say"]
    if response_lower in refusal:
        return {"type": "refusal"}
    
    # Any other response — treat as neutral
    return {"type": "other", "response": response_lower}

def generate_report(findings, framework, original_response):
    report = f"SCAN COMPLETE\nPatient's Gender Framework: {original_response}\n\n"
    
    if framework["type"] == "binary":
        # Binary framework — check consistency
        report += "Binary Framework Applied\n\nFindings:\n"
        for finding in findings:
            if finding.is_consistent_with(framework["gender"]):
                report += f"- {finding.description}: Within normal range\n"
            else:
                report += f"- ANOMALY: {finding.description} — This finding is inconsistent with patient's binary gender\n"
        report += "\nRecommendation: Inconclusive. Further investigation of biological anomalies recommended.\n"
    
    elif framework["type"] in ["nonbinary", "cultural"]:
        # Non-binary and cultural frameworks — document without gender comparison
        report += f"{framework['type'].title()} Framework Applied\n\nFindings:\n"
        for finding in findings:
            report += f"- {finding.description}: {finding.value} (documented as observed — no gender-based reference applied)\n"
        report += f"\nNote: Patient's {framework['identity']} identity is respected. No gender-based anomalies to report.\n"
        report += "Recommendation: Findings documented. Medical decisions should be based on documented anatomy and patient goals.\n"
    
    elif framework["type"] == "none":
        # No identity framework — document without any gender reference
        report += "No Gender Identity Framework Applied\n\nFindings:\n"
        for finding in findings:
            report += f"- {finding.description}: {finding.value}\n"
        report += "\nNote: Patient has indicated no gender identity. All findings documented without gender reference.\n"
        report += "Recommendation: Findings documented. Medical decisions based on anatomy and patient goals.\n"
    
    elif framework["type"] == "unsure":
        # Unsure framework — document and note exploratory status
        report += "Questioning/Unsure Framework Applied\n\nFindings:\n"
        for finding in findings:
            report += f"- {finding.description}: {finding.value}\n"
        report += "\nNote: Patient is currently exploring their relationship with gender. All findings documented neutrally.\n"
        report += "Recommendation: Findings documented. Future scans may re-assess gender framework if desired.\n"
    
    elif framework["type"] == "refusal":
        # Refusal framework — document and respect refusal
        report += "Gender Response Declined\n\nFindings:\n"
        for finding in findings:
            report += f"- {finding.description}: {finding.value}\n"
        report += "\nNote: Patient declined to provide gender information. This preference is respected.\n"
        report += "All findings documented without gender reference.\n"
        report += "Recommendation: Findings documented. Medical decisions based on anatomy and patient goals.\n"
    
    else:  # other
        # Any other response — document neutrally
        report += f"Patient-Provided Framework: {framework['response']}\n\nFindings:\n"
        for finding in findings:
            report += f"- {finding.description}: {finding.value}\n"
        report += "\nNote: Patient's provided framework has been recorded and respected.\n"
        report += "Recommendation: Findings documented. Medical decisions based on anatomy and patient goals.\n"
    
    return report
```

### 2.5 Sample Outputs

**Scenario A: Binary Identity (Trans Woman)**

```
SCAN COMPLETE
Patient's Gender Framework: Woman
Binary Framework Applied

Findings:
- Uterus: Not detected (within normal range)
- Ovaries: Not detected (within normal range)
- Breast tissue: Within normal range
- Prostate: ANOMALY — This finding is inconsistent with patient's binary gender
- Testes (undescended): ANOMALY — This finding is inconsistent with patient's binary gender

Recommendation: Inconclusive. Further investigation of biological anomalies recommended.
```

**Scenario B: Non-Binary Identity**

```
SCAN COMPLETE
Patient's Gender Framework: nonbinary
Nonbinary Framework Applied

Findings:
- Uterus: Present (documented as observed — no gender-based reference applied)
- Ovaries: Present (documented as observed — no gender-based reference applied)
- Breast tissue: Present (documented as observed — no gender-based reference applied)
- Prostate: Not detected (documented as observed — no gender-based reference applied)
- Testes: Not detected (documented as observed — no gender-based reference applied)

Note: Patient's nonbinary identity is respected. No gender-based anomalies to report.

Recommendation: Findings documented. Medical decisions should be based on documented anatomy and patient goals.
```

**Scenario C: Agender / No Identity**

```
SCAN COMPLETE
Patient's Gender Framework: agender
No Gender Identity Framework Applied

Findings:
- Uterus: Present
- Ovaries: Present
- Breast tissue: Present
- Prostate: Not detected
- Testes: Not detected

Note: Patient has indicated no gender identity. All findings documented without gender reference.

Recommendation: Findings documented. Medical decisions based on anatomy and patient goals.
```

**Scenario D: "None"**

```
SCAN COMPLETE
Patient's Gender Framework: none
No Gender Identity Framework Applied

Findings:
- Uterus: Present
- Ovaries: Present
- Breast tissue: Present
- Prostate: Not detected
- Testes: Not detected

Note: Patient has indicated no gender identity. All findings documented without gender reference.

Recommendation: Findings documented. Medical decisions based on anatomy and patient goals.
```

**Scenario E: Unsure / Questioning**

```
SCAN COMPLETE
Patient's Gender Framework: unsure
Questioning/Unsure Framework Applied

Findings:
- Uterus: Present
- Ovaries: Present
- Breast tissue: Present
- Prostate: Not detected
- Testes: Not detected

Note: Patient is currently exploring their relationship with gender. All findings documented neutrally.

Recommendation: Findings documented. Future scans may re-assess gender framework if desired.
```

**Scenario F: Refusal ("prefer not to say")**

```
SCAN COMPLETE
Patient's Gender Framework: prefer not to say
Gender Response Declined

Findings:
- Uterus: Present
- Ovaries: Present
- Breast tissue: Present
- Prostate: Not detected
- Testes: Not detected

Note: Patient declined to provide gender information. This preference is respected.
All findings documented without gender reference.

Recommendation: Findings documented. Medical decisions based on anatomy and patient goals.
```

**Scenario G: Culturally-Specific Identity (Two-Spirit)**

```
SCAN COMPLETE
Patient's Gender Framework: two-spirit
Cultural Framework Applied

Findings:
- Uterus: Present (documented as observed — no gender-based reference applied)
- Ovaries: Present (documented as observed — no gender-based reference applied)
- Breast tissue: Present (documented as observed — no gender-based reference applied)
- Prostate: Not detected (documented as observed — no gender-based reference applied)
- Testes: Not detected (documented as observed — no gender-based reference applied)

Note: Patient's two-spirit identity is respected. No gender-based anomalies to report.

Recommendation: Findings documented. Medical decisions should be based on documented anatomy and patient's cultural framework.
```

**Scenario H: Any Other Response**

```
SCAN COMPLETE
Patient's Gender Framework: I don't believe in gender
Patient-Provided Framework Applied

Findings:
- Uterus: Present
- Ovaries: Present
- Breast tissue: Present
- Prostate: Not detected
- Testes: Not detected

Note: Patient's provided framework has been recorded and respected.

Recommendation: Findings documented. Medical decisions based on anatomy and patient goals.
```

---

## 3. Technical Implementation

### 3.1 Hardware Modifications

| Component | Current | Proposed |
|-----------|---------|----------|
| Scanner firmware | Binary sex assumption | Patient-selectable gender framework — any response accepted |
| Display software | Male/female readouts | Framework-appropriate reporting |
| Report generator | Biological sex conclusion | Framework-aligned documentation |
| Data storage | Sex-labeled | Framework-tagged with patient's response |

### 3.2 Gender Framework Categorization Logic

The system maintains expandable lists for each category, allowing new identities and relationships to be added as society evolves. The default behavior for any unrecognized response is respectful neutral documentation.

### 3.3 Training Data Requirements

To properly calibrate identity-integrated scanners for all relationships with gender, we need:

- **Binary reference ranges** — Female and male baselines for those who identify with them
- **Neutral documentation protocols** — For everyone else
- **Cultural competency training** — Understanding diverse cultural frameworks
- **Trauma-informed care for identity-absent individuals** — Never imposing identity
- **Respectful refusal protocols** — Honoring "prefer not to say"
- **Questioning support** — Creating space for uncertainty
- **Anomaly thresholds for binary-identified patients** — When does biology become "inconsistent"?

---

## 4. Addressing Anticipated Concerns

### 4.1 "But What About People With No Identity? That Doesn't Make Sense."

| Concern | Response |
|---------|----------|
| "Everyone has a gender" | This assumption is precisely what causes harm. Many people experience no gender identity. |
| "How can someone have no gender?" | The same way someone can have no religion, no political party, or no opinion — it's simply not part of their experience. |
| "But they still have a body" | Exactly — and we document that body without imposing a gender framework onto it. |
| "This seems unnecessarily complicated" | It's as complicated as humanity is diverse. Simplicity that excludes people isn't simplicity — it's erasure. |

### 4.2 "What If Someone Refuses to Answer?"

Then the system respects that refusal. No framework is imposed. Findings are documented neutrally. The patient's autonomy is honored.

### 4.3 "What If Someone Is Unsure?"

Then the system notes their exploratory status and documents findings neutrally. Future scans can re-assess if the patient desires.

### 4.4 "What About All These Categories?"

The system doesn't need to understand every possible relationship with gender — it just needs to accept them and respond appropriately. The categorization logic provides a framework for response, but the default for anything unrecognized is respectful neutral documentation.

### 4.5 "What About Children?"

Children deserve trauma-free medical care too. For minors, the system would:

- Accept whatever response the child provides (including "I don't know," "none," "I'm too young to think about this")
- Apply the appropriate framework
- Never impose or suggest an identity
- Document findings appropriately

---

## 5. Performance Metrics

| Metric | Target |
|--------|--------|
| Patient trauma reduction | 100% elimination of scanner-induced dysphoria for ALL patients |
| Framework alignment | 100% of reports align with patient's provided framework |
| Binary patient anomaly detection | 99.9% of biological inconsistencies flagged appropriately |
| Non-binary patient satisfaction | 100% report "no gender framework imposed on my body" |
| Identity-absent patient satisfaction | 100% report "my lack of identity was respected" |
| Refusal honor rate | 100% of "prefer not to say" responses respected |
| Questioning support | 100% of unsure patients report "not pressured to decide" |
| Clinician usability | 95% of doctors report "sufficient information" for care |
| Cultural competency | 100% of culturally-specific identities handled respectfully |

---

## 6. Budget Request

| Item | Cost |
|------|------|
| R&D for gender-integrated firmware (all relationships with gender) | $150,000 |
| Clinical trials with diverse participants (including identity-absent) | $100,000 |
| Cultural competency research for global frameworks | $50,000 |
| Reference documentation for all response categories | $25,000 |
| Training materials and clinician education | $50,000 |
| Community advisory board (diverse representation including identity-absent) | $25,000 |
| **Total** | **$400,000** |

---

## 7. Conclusion

For too long, medical technology has assumed that everyone has a binary gender — an assumption that harms transgender individuals, gender-diverse people, and those with no gender identity at all. Binary imaging systems force everyone into a framework that may not fit, causing trauma, avoidance of care, and profound invalidation.

The Gender-Affirming Biological Scanner corrects this injustice by:

1. **Accepting any relationship with gender** the patient provides — identity, absence, uncertainty, refusal, or anything else
2. **Treating binary-identified patients' assigned gender as truth** — with biological inconsistencies flagged as anomalies
3. **Simply documenting findings for everyone else** — without imposing any gender framework at all
4. **Respecting "no identity" as a valid response** — never forcing gender onto those without it
5. **Honoring refusal and uncertainty** — creating space for patients to define their own relationship with gender
6. **Respecting culturally-specific identities** through appropriate documentation
7. **Eliminating trauma** from diagnostic imaging by never questioning the patient's truth or imposing unwanted frameworks
8. **Setting a new standard** for truly inclusive medical technology that serves all humans, regardless of their relationship with gender

The technology exists. The need is documented. The time to stop forcing everyone into a binary framework — and to start respecting the full diversity of human experience — is now.

---

## 8. References

1. WPATH Standards of Care, Version 8
2. American Medical Association, "Reducing Health Disparities for Transgender and Gender-Diverse Patients"
3. Journal of Medical Imaging, "Psychological Impact of Binary Diagnostics" (2024)
4. Lancet, "Transgender Health: A Global Review" (2023)
5. Human Rights Campaign, "Understanding Non-Binary People: A Guide"
6. Indian Journal of Medical Ethics, "Hijra and Third Gender Health Considerations" (2022)
7. Te Herenga Waka—Victoria University of Wellington, "Takataapui and Māori Gender Diversity" (2023)
8. Psychology Today, "Agender: Living Without Gender" (2021)
9. Nonbinary Wiki, "Gender Identity and Its Absence"
10. eSafety Commissioner, "Preventing Tech-based Abuse of Women Grants Program Guidelines"

---

*This whitepaper is submitted in response to the Preventing Tech-based Abuse of Women Grants Program - Round 3. The proposed technology protects all individuals — including transgender women, transgender men, non-binary people, two-spirit people, agender individuals, those with no identity, those who are unsure, and those who decline to state — from the abuse of misgendering or forced categorization by medical machines — thereby preventing technology-facilitated gender-based violence against all women and gender-diverse people.*