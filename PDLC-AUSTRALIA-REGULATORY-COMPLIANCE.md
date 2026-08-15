# Regulatory framework map — importing and supplying PDLC smart film in Australia

**Date:** 15 August 2026
**Scope:** Self-adhesive PDLC film imported from China (or Malaysia), supplied and installed in Australia.
**Companion doc:** `PDLC-MANUFACTURER-PRICING-RESEARCH.md`

> This is a research summary to structure your compliance work, not legal advice. The electrical certification and building-code items in particular should be confirmed with a certification body and a fire/building consultant before you supply commercially.

---

## The core structural point

**You are not importing one product. You are importing three regulated things, and they sit under completely different regimes:**

| # | The thing | Regulatory character | Primary regime |
|---|---|---|---|
| 1 | **The film itself** | Building product / plastic article | NCC + glazing standards + ACL. Lightly regulated. |
| 2 | **The driver / controller / remote** | Mains electrical equipment | EESS + state electrical safety law + ACMA. **Heavily regulated.** |
| 3 | **The installed assembly** | Building work + electrical work | NCC, AS 1288, AS/NZS 3000, state licensing |

Almost every importer gets caught on **#2**, because the film is the product they think they're buying and the driver is treated as an accessory that "comes in the box." Regulators do not see it that way. A US$12 transformer carries more compliance obligation than US$10,000 of film.

Layered over all three is the **Australian Consumer Law**, which makes you — not the Chinese factory — the legally responsible manufacturer.

---

## 1. Electrical safety — EESS and state regimes

**The single highest-consequence framework for you.**

### The rules

In-scope electrical equipment is equipment rated **above 50V AC RMS and below 1000V AC RMS**, that is **"designed or marketed as suitable for household, personal or similar use."** Critically, the in-scope definition notes it is *immaterial whether the equipment is also designed or marketed for commercial or industrial purposes* — so "we only sell to commercial projects" is not an exit from this regime if the product is also suitable for homes. PDLC film is marketed for bathrooms and residential partitions, so assume you are in.

Three risk levels apply:

| Level | Requirements |
|---|---|
| **Level 1** (low) | Electrically safe + meets standard, RCM marked, documentary evidence in English held, linked to a registered Responsible Supplier |
| **Level 2** (medium) | The above **+ equipment registered on the national EESS database** + a compliance folder produced within 10 days on request |
| **Level 3** (high) | The above **+ a valid Australian/NZ-issued Certificate of Conformity** from a Recognised External Certification Scheme, before registration |

### How this lands on a PDLC driver

**AC adaptors, power supplies and battery chargers supplied for household or personal use are Risk Level 3** — the top tier, requiring mandatory third-party safety certification, not self-declaration.

The relevant standards are **AS/NZS 61558.2.16** (switch-mode types) or **AS/NZS 61558.2.6** (ferromagnetic), under the AS/NZS 61558.1 general standard.

Two wrinkles worth understanding before you talk to a certifier:

- The EESS "Power supply or charger" item is defined as providing **output not exceeding 50V AC or 120V ripple-free DC**. Many PDLC drivers output **48–65V AC**. A driver above 50V AC output may fall outside that specific item definition — but it is still 240V-input mains equipment and must still meet the essential safety requirements (AS/NZS 3820) under state electrical safety law and carry RCM. **Do not read the >50V output as an escape hatch.** Get it determined properly.
- If the driver is integrated into a wall-plate controller or a WiFi hub, the classification may shift again.

### Jurisdictional split — this catches people

- **EESS states:** Queensland, Victoria, Western Australia, Tasmania (plus NZ)
- **NSW is NOT in the EESS.** It retains its own **declared articles** system. NSW requires an *Australian* Certificate of Approval and an approval number marked on the article (format `ABC-XXXXXX-EA`) **in addition to** the RCM. **Overseas certificates and approval marks are explicitly not acceptable.**
- An approval gained in one State/Territory is accepted in all others — so getting it right once is enough, but you must get it right in the right scheme.

If you're selling into NSW at all, budget for the NSW approval path specifically.

### The "Responsible Supplier" obligation

The Responsible Supplier **must be an Australian legal entity**. As the importer, that is you. You cannot push this onto the Chinese factory — the certificate *applicant* may be foreign, but the Responsible Supplier cannot be.

### What you must do

1. Get the driver's exact model determined for risk level and applicable standard by a certification body (SAA Approvals, Certification Body Australia, TÜV, Austest, C-PRAV all operate here).
2. Obtain an **Australian or NZ-issued Certificate of Conformity** if Level 3. Chinese CB/CE/CCC reports may be usable as *input* to that certification but are not a substitute for it.
3. Register your entity as a **Responsible Supplier** on the EESS database.
4. Register the equipment on the EESS database and link it to your registration.
5. Apply the **RCM** mark per AS/NZS 4417.1.
6. If selling into NSW, obtain the NSW approval and mark the approval number.
7. Hold the compliance folder — retrievable within 10 days.

### The pragmatic alternative

**Buy film only, and source RCM-certified drivers from an Australian supplier who has already done this work.** This transfers the entire Level 3 certification burden to someone who has already paid for it. It typically costs more per driver and saves five figures and several months. For your 50–500 m² volume band, this is almost certainly the right call — the certification cost does not amortise over your volume.

**Never accept "we have CE" as an answer. CE is not RCM and carries no legal weight in Australia.**

---

## 2. EMC and radiocommunications — ACMA

### EMC (applies to every driver)

The driver is an electrical device that must comply with the **Radiocommunications (Electromagnetic Compatibility) Standard**. This is a **self-declaration** regime — no third-party certification required, but the evidence burden is on you.

Obligations:
- Register on the **national database as a Responsible Supplier** *before* applying the RCM
- Hold a **compliance folder** (test reports + Declaration of Conformity)
- Sign the **Declaration of Conformity**
- Apply the RCM
- **Keep records for 5 years after you cease supplying the product**, produceable to ACMA **within 10 working days** of an inspection notice

Note the RCM is a single mark doing double duty — it signals both electrical safety (EESS) and EMC (ACMA) compliance. Both regimes must independently be satisfied.

### Radiocommunications (only if there's a radio)

Most PDLC kits ship with an RF remote, and increasingly a WiFi/Bluetooth module or app control. **The moment there is an intentional transmitter, a third framework attaches:**

- Compliance with the **Radiocommunications (Compliance Labelling – Devices) Notice 2014**
- The short-range devices standard **AS/NZS 4268:2017**
- EME/RF exposure record

Useful practical point: **existing EU RED or FCC reports can generally be used to demonstrate AS/NZS 4268 compliance** — EN 300 328 (2.4 GHz WiFi/Bluetooth), EN 301 893 (5 GHz WiFi), EN 300 220 (sub-1 GHz remotes). So ask the factory for the **full RED or FCC test report**, not the certificate. If they only have a certificate, the report exists somewhere and you should insist on it.

**Simplification lever:** specifying a hardwired/wall-switch driver with no radio removes this entire framework. If you don't need app control, don't import it.

---

## 3. Electrical installation — AS/NZS 3000 and state licensing

Separate from product compliance. The **fixed 240V wiring to the driver is electrical work** and must be performed by a **licensed electrician** under state law, to **AS/NZS 3000 (Wiring Rules)**.

The extra-low-voltage output side (driver → film busbar) is generally not licensed electrical work, but the mains side always is.

Practical consequences:
- Your installer crew cannot connect the driver to mains unless licensed, or you sub-contract that step
- The electrician issues a **Certificate of Electrical Safety** (or state equivalent) — collect and file these; they are your evidence trail if a fire is later attributed to the installation
- Budget for it: it materially changes your installed-cost model versus "film only, peel and stick"

---

## 4. Building regulation — NCC, glazing and fire

### 4a. Glazing safety — AS 1288 and AS/NZS 2208

**This is where the most dangerous misconception sits.**

There is a legitimate product category — **safety window film** — that is tested to **AS/NZS 2208** (impact test simulating a child's head at running speed, plus a weathering test) and *can* upgrade annealed glass to **Grade A safety glazing**, subject to pane-size limits (3mm panes under 2m², 6mm panes up to 3m²).

**PDLC film is not that product.** It is not tested or certified to AS/NZS 2208. Therefore:

- ❌ Applying PDLC film to annealed glass **does not** create Grade A safety glazing
- ❌ It does **not** satisfy AS 1288 in any location requiring safety glass — doors, side panels, bathrooms, shopfronts, and generally any glazing whose bottom edge is within **1 metre of the floor**
- ✅ Applying PDLC over glass that is *already* compliant safety glass (toughened/laminated) is fine — but you must not obscure the existing safety marking

**Responsibility allocation, per the industry association:** product compliance to AS/NZS 2208 is **the distributor's responsibility, not the installer's**, and it is also the distributor's responsibility to provide the safety labels required by AS 1288. As the importer/distributor, that is you.

**What you must do:** specify in writing, on every quote and installation instruction, that PDLC film does not confer safety glazing status and that the substrate must independently comply with AS 1288. Have the installer or client confirm the substrate glass type before install. This one paragraph is your best liability protection in the entire document.

Also relevant: AS 1288's **"making glass visible"** provisions — a partition that switches from frosted to fully clear creates exactly the collision hazard those provisions exist to prevent. Worth a manifestation/marking assessment on large clear-state partitions.

### 4b. Thermal stress fracture — an engineering risk, not just a paper one

Window film increases the solar absorption of the glass assembly. The centre of the pane heats while the frame-shaded edge stays cool; the resulting tension cracks the glass. **Annealed glass with film should always be assessed for film-to-glass compatibility.** Industry guidance recommends single-pane annealed glass stay under **65% total solar absorption** and dual-pane annealed under **50%**.

PDLC in its off (scattering/opaque) state is a strongly light-modifying layer, so this is a live risk on any externally-exposed glazing, and factors include glass type and thickness, pane size, external shading patterns, frame type and solar intensity — Australian solar loads being at the high end globally.

**What you must do:** obtain solar absorption data from the factory, and run a thermal stress assessment (film suppliers' compatibility charts, or a glazing engineer) for any external application on annealed glass. Restrict to interior partitions and already-toughened external glazing where you can — the safest commercial position is "interior partitions only" unless engineered otherwise.

### 4c. Fire hazard properties — NCC Specification 7

**NCC Specification 7** governs fire hazard properties of linings, materials and assemblies in **Class 2–9 buildings** (i.e. all commercial and multi-residential). Materials are assigned a **Group Number 1–4** determined per **AS 5637.1**, and many applications require **Group 1 or Group 2**.

Two points that matter for PDLC:

- The NCC requires fire hazard properties to relate to the material **as installed**, not the base material in isolation — so a film-on-glass assembly, not the film on its own
- Where there are **joints, gaps or openings**, the cheaper predictive method (AS/NZS 3837 cone calorimeter) **is not valid**; you need full room-burn testing to **AS ISO 9705**

This is expensive and is genuinely uncertain territory for retrofit film on glass partitions. **Action:** get a fire engineer's opinion on whether PDLC on glass partitions is caught as a wall lining in your target applications *before* you pitch commercial fitouts. If it is caught and you have no group number, you cannot supply into those projects. This is the item most likely to block a commercial channel, and the one I'd resolve first.

### 4d. Energy performance claims — WERS for Film / Section J

If you make **any** energy-efficiency claim (U-value, SHGC, "reduces cooling costs"), the credible route is **WERS For Film**, run under the Australian Fenestration Rating Council. Films must be listed on the **IGDB** before applying for WERS accreditation. WERS ratings are third-party certified to AFRC requirements, NCC-compliant, and usable for **Section J** commercial and **BASIX** residential compliance.

**Without WERS accreditation you can still sell the film — you just cannot make quantified energy claims**, and doing so exposes you under ACL s29 (below). Most PDLC importers should simply not make energy claims until accredited.

---

## 5. Customs and border

### Tariff classification — genuinely ambiguous, and it matters

PDLC film sits on a real classification boundary:

- **3919** — self-adhesive plates, sheets, film of plastics
- **9013.80** — liquid crystal devices not more specifically provided for

Rulings show LCD panels classified to 9013.80 and self-adhesive display-industry films to 3919. Which applies to PDLC depends on essential character, and there is a defensible argument either way.

**Why you should care even though the duty is 0%:** under ChAFTA the rate is nil either way, so there's no duty at stake — but **the tariff code on your Certificate of Origin must match the code on your import declaration.** A mismatch is the most common reason preferential treatment gets denied at the border. Get a **customs broker to confirm the classification, or apply to the ABF for a tariff advice**, and then tell your supplier which code to put on the Form F.

### ChAFTA preferential rate

Duty is **0%** on Chinese-origin goods with a valid **Form F Certificate of Origin** (ChAFTA eliminated tariffs on 100% of Chinese exports from 1 January 2019). Malaysian origin is likewise 0% under MAFTA/AANZFTA.

**Put the Certificate of Origin in the proforma invoice as a required shipping document**, alongside the packing list and B/L. Chasing it after the container lands is expensive.

### GST

**10% GST** on customs value + duty + freight + insurance. **Recoverable as an input tax credit if you're GST-registered.** If you import regularly, look at the **Deferred GST scheme** — it moves GST from a cash payment at the border to a BAS entry, which is a meaningful working-capital improvement at your order sizes.

---

## 6. Australian Consumer Law — the one that actually bites

### You become the manufacturer

**ACL section 7** deems an importer to be the **manufacturer** of goods where the actual manufacturer **does not have a place of business in Australia**. None of the Chinese factories on your shortlist do.

The consequences are substantial and are the reason the "5-year warranty" from Filmbase matters less than it appears:

- You carry the **manufacturer's consumer guarantees** (ACL ss 58–59) — acceptable quality, fitness for purpose, spare parts and repair facilities, and compliance with express warranties
- **These guarantees cannot be excluded, restricted or modified.** Any contract term purporting to do so is **void**
- The Chinese factory may be concurrently liable in theory, but your customer's remedy runs against **you**, and pursuing a Linyi factory from Australia is not a practical recovery path

**Practical translation:** the factory warranty is a *commercial recovery mechanism between you and them*, not a shield between you and your customer. Price accordingly — build a warranty reserve into your margin, and negotiate the factory warranty as an indemnity you can actually call on (defined remedy, held retention, or supplier-funded replacement stock).

This is the strongest argument for the Category A supplier over the Category B floor-price supplier: **you are absorbing the failure risk either way, so the film's actual durability is your P&L, not the factory's.**

### Misleading conduct — ss 18 and 29

Claims about lifespan ("10–15 years", "50,000 hours"), UV blocking, energy savings, and privacy performance must be substantiated. Repeating a Chinese factory's marketing claim without evidence is your misrepresentation, not theirs. The ACCC actively enforces here.

**Action:** strip every unsubstantiated claim from your marketing and only reinstate what you hold test data for.

### Written warranties — the mandatory text

If you give a written **warranty against defects**, ACL regulations prescribe **mandatory wording** that must accompany it (the "Our goods come with guarantees that cannot be excluded under the Australian Consumer Law…" text) plus specified details about what you'll do, at whose expense, and how to claim. Get your warranty document drafted to this — a non-compliant warranty document is itself a breach.

### Mandatory injury reporting — 2 days

If you become aware of a **death, serious injury or serious illness** associated with a product you supplied, you **must report to the ACCC within 2 days** via the mandatory reporting webform. Failure is a **criminal offence** or attracts pecuniary penalties. Reports are confidential and are **not an admission of liability**.

Given the product involves mains electricity and glass, this is not theoretical. **Put a written incident-escalation procedure in place before your first install**, so a field report reaches a decision-maker inside 48 hours.

### Recalls

Voluntary recall must be notified to the responsible Minister within **2 days** of initiating it. The ACCC can order a compulsory recall if a supplier's action is unsatisfactory.

**Action:** maintain **batch/lot traceability** — which roll went to which job. Without it, a recall becomes a total recall of everything you've ever sold. This is a cheap discipline now and an existential one later.

### Product liability — ACL Part 3-5

Separate strict-liability regime for goods with a **safety defect**. Carry **product liability insurance** and confirm your policy covers you in your **deemed-manufacturer** capacity, not merely as a reseller. Many standard retail policies do not. Check this specifically with your broker.

---

## 7. Industrial chemicals — AICIS

**Likely not applicable, but document the determination.**

AICIS regulates the introduction (import/manufacture) of industrial chemicals. However, **articles that are not intentionally designed to release chemicals are not regulated as industrial chemicals**, and if you only import such articles you are **not required to register or categorise**. The distinction AICIS draws is a table (an article, unregulated) versus a ballpoint pen (designed to release ink, regulated).

PDLC film is a sealed laminate — the liquid crystal is encapsulated and is not intended to be released in normal use. On that basis it reads as an **article and outside AICIS**.

**Action:** this is a judgement call, not a certainty, and registration obligations were revised effective 1 September 2026. Record your reasoning in a short file note, and if you ever import bulk adhesive, cleaning solutions, or slip solution alongside the film, **those are separate introductions and may well be caught.** Re-check then.

---

## 8. Work health and safety

Not a product regime, but it governs your installation crews under state WHS Acts: working at heights, glass handling, manual handling of 30m rolls, and electrical safety during install. Standard SWMS obligations apply. If you subcontract installation, your WHS duty as a PCBU is not discharged by the subcontract — you retain a duty to consult and coordinate.

---

## Compliance ownership — who does what

| Obligation | Can push to factory | Must own yourself |
|---|---|---|
| Film technical data, solar absorption, test reports | ✅ Demand as PO condition | |
| Certificate of Origin (Form F) | ✅ PO condition | |
| Driver test reports (CB / RED / FCC) | ✅ Demand full reports, not certificates | |
| **Australian Certificate of Conformity (Level 3)** | ❌ | ✅ Or buy pre-certified AU drivers |
| **EESS Responsible Supplier registration** | ❌ Must be an AU entity | ✅ |
| **NSW declared-article approval** | ❌ | ✅ |
| **ACMA DoC + compliance folder + 5-yr records** | ❌ | ✅ |
| **RCM marking** | Factory may apply it, but under your authority | ✅ You carry the liability |
| AS 1288 substrate compliance + safety labelling | ❌ | ✅ Distributor obligation |
| Thermal stress assessment | Partly (data) | ✅ The assessment |
| NCC Spec 7 group number | ❌ | ✅ If required for your applications |
| WERS accreditation | ❌ | ✅ Only if making energy claims |
| **ACL consumer guarantees** | ❌ **Cannot be excluded or transferred** | ✅ |
| Batch traceability + incident reporting | ❌ | ✅ |
| Licensed electrical installation | ❌ | ✅ Via licensed sub |

---

## Recommended sequence

**Before you place any order:**
1. Decide the driver strategy — **strongly recommended: buy film only, source RCM-certified drivers in Australia.** This deletes items 1 and 2 above almost entirely.
2. Get a fire engineer's read on NCC Specification 7 exposure for your target applications. This is the item most likely to close a channel.
3. Confirm tariff classification with a broker; instruct the supplier on the Form F code.

**Before you supply anything:**
4. If importing drivers: certification → Responsible Supplier registration → equipment registration → RCM. Add NSW approval if selling there.
5. Draft ACL-compliant warranty documentation and strip unsubstantiated marketing claims.
6. Write the AS 1288 disclaimer into quotes and installation instructions.
7. Confirm product liability insurance covers deemed-manufacturer status.
8. Stand up batch traceability and a 48-hour incident escalation procedure.

**Ongoing:**
9. Retain compliance records 5 years past last supply.
10. Re-check AICIS if you ever import ancillary chemicals.

---

## The short version

Three things carry real risk, and they aren't the ones importers usually worry about:

1. **The driver, not the film, is the regulated product** — Level 3 electrical equipment requiring Australian certification. Solve it by buying certified drivers locally rather than importing them.
2. **PDLC film is not safety glazing** and never makes annealed glass compliant with AS 1288. Get this in writing on every quote.
3. **ACL section 7 makes you the manufacturer.** The factory warranty protects your margin; it does not protect you from your customer, and it cannot be contracted away.

Everything else is process and paperwork.

---

## Sources

- [EESS — Electrical Equipment Safety System](https://www.eess.gov.au/)
- [EESS — In-scope electrical equipment definitions and risk levels v4.3 (PDF)](https://www.eess.gov.au/wp-content/uploads/2024/07/EESS-Inscope-Equipment-Definitions-and-Risk-Levels-v4.3-Approved.pdf)
- [EESS — Registration, Responsible Supplier](https://www.eess.gov.au/registration/registration-responsible-supplier/)
- [EESS — Level 3 electrical equipment](https://www.eess.gov.au/registration/registration-in-scope-electrical-equipment/level-3/)
- [EESS — Level 2 electrical equipment](https://www.eess.gov.au/registration/registration-in-scope-electrical-equipment/level-2/)
- [EESS — ACMA requirements, use of RCM](https://www.eess.gov.au/rcm/acma-requirements-use-of-rcm/)
- [Certification Body Australia — power supply and battery charger certification, Level 3](https://certificationbody.com.au/electrical-safety-certification-for-power-supplies-and-battery-chargers-eess-updated-information-bulletin-v2-0-related-to-the-certification-requirements-and-correct-standards/)
- [Energy Safe Victoria — EESS legislation and regulations](https://www.energysafe.vic.gov.au/industry-guidance/electrical/appliances-equipment-and-manufacurers/eess-legislation-and-regulations)
- [ERAC — Equipment safety in Australia and New Zealand](https://www.erac.gov.au/equipment/equipment-safety-in-australia-and-new-zealand/)
- [NSW Government — approved electrical articles register](https://www.nsw.gov.au/legal-and-justice/consumer-rights-and-protection/safety/electrical-safety/approved-electrical-articles-register)
- [NSW Fair Trading — Safe Electrical Goods Retailer Guide (PDF)](https://www.fairtrading.nsw.gov.au/__data/assets/pdf_file/0016/563110/Safe-Electrical-Goods-Retailer-Guide.pdf)
- [TÜV — EESS / RCM mark for Australia and New Zealand](https://www.tuv.com/market-access-services/en/certification-filter/electrical-equipment-safety-system-(eess)-rcm-mark-for-australia-new-zealand.html)
- [C-PRAV — IEC/AS-NZS 61558 for transformers](https://c-prav.com/au/electrical-product-compliance-safety-testing/iec-61558-for-transformers/)
- [EMC Bayswater — RCM radiocommunications requirements for Australia](https://www.emcbayswater.com.au/blog/emc-testing/wireless-radio-transmitters/rcm-radiocommunications-requirements-australia/)
- [In Compliance Magazine — Australian radiocommunications, EMC and EMF regulatory requirements](https://incompliancemag.com/australian-radio-communications-emc-and-emf-regulatory-requirements/)
- [WFAANZ — architectural window film regulations](https://www.wfaanz.org.au/regulations-architectural/)
- [WFAANZ — WERS For Film](https://www.wfaanz.org.au/wers-for-film/)
- [AGWA — Window Energy Rating Scheme (WERS)](https://www.agwa.com.au/WERS/WERS/How-WERS-Works.aspx)
- [NCC — Specification 7, fire hazard properties](https://ncc.abcb.gov.au/editions/ncc-2022/adopted/volume-one/c-fire-resistance/7-fire-hazard-properties)
- [Jensen Hughes — fire hazard properties of internal wall and ceiling linings](https://www.jensenhughes.com/pacific/insights/fire-hazard-properties-of-internal-wall-and-ceiling-linings)
- [NGS — thermal stress: film-to-glass compatibility (PDF)](https://www.ngs.inc/wp-content/uploads/2017/12/GlassBreakageExplanation.pdf)
- [Viridian — technical briefing, thermal stress and thermal fracture in glass (PDF)](https://www.viridianglass.com/wp-content/uploads/2024/04/thermal_stress_and_thermal_fracture_in_glass.pdf)
- [Prosper Law — what is a deemed manufacturer in Australia](https://prosperlaw.com.au/what-is-a-deemed-manufacturer-in-australia/)
- [HWL Ebsworth — ACL suppliers and manufacturers, ultimate liability](https://hwlebsworth.com.au/the-australian-consumer-law-suppliers-and-manufacturers-who-is-ultimately-liable-to-consumers-for-defective-goods/)
- [LegalVision — legal considerations for importers under the ACL](https://legalvision.com.au/legal-considerations-of-importers-under-australian-consumer-law/)
- [ACCC Product Safety — make a mandatory report](https://www.productsafety.gov.au/business/make-a-mandatory-report)
- [ACCC — product safety responsibilities](https://www.accc.gov.au/business/selling-products-and-services/product-safety-responsibilities)
- [AICIS — introductions that don't require categorisation and registration](https://www.industrialchemicals.gov.au/business/getting-started-registration-importing-and-manufacturing/introductions-dont-require-categorisation-and-registration)
- [AICIS — what is registration and who must register](https://www.industrialchemicals.gov.au/business/getting-started-registration-importing-and-manufacturing/what-registration-and-who-must-register)
- [DFAT — guide to using ChAFTA to export or import](https://www.dfat.gov.au/trade/agreements/in-force/chafta/doing-business-with-china/guide-to-using-chafta-to-export-or-import)
- [US ITC / CBP rulings — HS 9013.80.90 liquid crystal devices](http://www.faqs.org/rulings/tariffs/90138090.html)
