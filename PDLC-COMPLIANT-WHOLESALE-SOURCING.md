# Finding a compliant wholesale supplier — PDLC smart film, Australia

**Date:** 15 August 2026
**Companion docs:** `PDLC-MANUFACTURER-PRICING-RESEARCH.md`, `PDLC-AUSTRALIA-REGULATORY-COMPLIANCE.md`

---

## The honest answer first

**No supplier can be "compliant with each regulatory issue" on your behalf.** The obligations split into two groups, and only one group is transferable.

### Transferable — a supplier can carry these for you

| Obligation | Transferable because |
|---|---|
| EESS Level 3 certification of the driver | Attaches to whoever imports the equipment |
| EESS Responsible Supplier registration | Attaches to the importing Australian entity |
| NSW declared-article approval | Same |
| ACMA EMC Declaration of Conformity + compliance folder | Attaches to the importer/manufacturer |
| RCM marking authority | Follows the above |
| AS/NZS 4268 radio compliance | Attaches to the importer |
| Tariff classification, Form F, customs clearance | Whoever is importer of record |

### Non-transferable — these stay with you no matter who you buy from

| Obligation | Why it stays |
|---|---|
| **ACL consumer guarantees to your customer** | Cannot be excluded, restricted or modified by any contract term |
| **AS 1288 substrate compliance + safety labelling** | A *distributor* duty — if you distribute, it's yours |
| **NCC Specification 7 group number** for your applications | Attaches to the specific installed assembly |
| **Thermal stress assessment** per job | Job-specific engineering |
| **Mandatory ACCC injury reporting (2 days)** | Applies to *anyone in the supply chain* |
| **Batch traceability** | Only you know which roll went to which job |
| **Licensed electrical installation** | Attaches to the installer |
| **WHS duties** | Attach to you as PCBU |

So the real question isn't "who is compliant" — it's **"which sourcing model moves the expensive, hard obligations off my plate?"**

---

## The three sourcing models

| | **A. Direct import** | **B. AU wholesale** | **C. Tier-1 brand** |
|---|---|---|---|
| Buy from | Chinese factory | Australian distributor | Gauzy / equivalent |
| Est. cost/m² | **AUD $53–78** landed | **AUD $200–450** | Premium, quoted |
| EESS certification | ❌ You do it (Level 3, ~$10–25k, months) | ✅ Theirs — *verify* | ✅ Theirs |
| Responsible Supplier | ❌ You register | ✅ Theirs | ✅ Theirs |
| NSW approval | ❌ You obtain | ✅ Theirs | ✅ Theirs |
| ACMA DoC + folder | ❌ Yours | ✅ Theirs | ✅ Theirs |
| **ACL deemed manufacturer (s7)** | ❌ **You are it** | ✅ They are (they're the importer) | ✅ They are |
| Technical data for AS 1288 / thermal / NCC | Patchy | Should exist — *verify* | ✅ Documented |
| Margin | Highest | Compressed | Thinnest |

**The compliance cost of Model A does not amortise over 50–500 m².** Certification is a fixed five-figure cost plus months of lead time; at 200 m² that's AUD $50–125/m² of pure compliance overhead, which erases the entire price advantage over Model B. Direct import only makes economic sense above roughly 2,000–3,000 m²/year — i.e. the volume tier you'd get to *after* proving the market on Model B.

**Recommendation: start on Model B, move to Model A once volume justifies the certification spend.** That is also the sequence that lets you learn the failure modes on someone else's warranty.

---

## Australian wholesale candidates

I searched for Australian suppliers who could act as the compliant upstream. Here is what each actually publishes — and the gaps.

### Sketch Australia Pty Ltd — most transparent, but a compliance gap

- **Entity:** Sketch Australia Pty Ltd, **ABN 94 657 937 365** — a verifiable Australian legal entity, which is the threshold requirement for Responsible Supplier status
- **Location:** 2/61 Industrial Circuit, Cranbourne West VIC 3977; showrooms Melbourne & Sydney; Australia-wide delivery
- **Price:** **AUD $450/m² incl. GST supply-only** — film cut to size, transformer matched to area, pre-fitted busbar, remote controller, pre-dispatch tested
- **Warranty:** 2 years film, 1 year transformer
- **Trade:** B2B program referenced, terms not published
- **Installation:** state that hardwired 240V connection requires a licensed electrician ✅ correct

**🚩 The gap:** their published certifications are **CE, FCC and RoHS**. That is precisely the non-compliant answer. **None of those three has any legal standing in Australia.** The page does not claim RCM, SAA, or EESS registration.

They also state no electrician is needed for standard power-point connection — which means a **plug-in transformer**, and a plug-in power supply for household use is **Risk Level 3 in-scope equipment** requiring an Australian Certificate of Conformity and EESS registration.

This may simply be an under-documented website rather than an actual gap. **Ask them directly for their EESS Responsible Supplier number and the equipment registration number for the transformer**, then verify it yourself (method below). If they can produce it, they are a strong Model B candidate on price and transparency. If they can't, buying from them does not transfer the electrical risk — it just moves it one step up a chain that also fails.

### AI Smart Glass — official Smart Tint® reseller

- Australian-owned/managed; reseller of SmartFilm® / Smart Tint® (US-manufactured)
- "Become an AI Installer" trade program exists
- **Gaps:** no ABN, no certifications, no warranty terms, no pricing published. Describes itself as "official reseller" — **not** as importer or Responsible Supplier, which are different roles

**Angle worth testing:** the underlying product is **US-manufactured** (Smart Tint, ETL/UL listed, 3–5 yr warranty). US manufacture means a stronger technical file to build an Australian certification on, and avoids the "90% of Chinese factories don't make their own ITO" quality problem. Price is the issue — Smart Tint's own published pricing runs USD $194–635/m².

### Global Smart Film — Adelaide, dealer network

- Based in Adelaide SA, dealer network across Australia; supplies **PrivaSee** PDLC film and smart glass, plus Artscape decorative films
- A dealer network implies a real wholesale tier
- **Gaps:** no ABN, no certifications, no warranty, no pricing published

### Gauzy (via distribution partners) — the compliance-first option

- Genuine tier-1 manufacturer; the only company working in both **SPD and PDLC**; LCG® product line
- Australia-wide coverage through local partners with regional sales reps; Sydney, Melbourne, Brisbane, Perth
- Aerospace and automotive OEM supply chains mean a real quality system and a real technical file

**This is the answer if "compliant with everything" is a hard requirement and price is secondary** — e.g. if you're supplying government, healthcare, or tier-1 commercial where documentation gets audited. It is the wrong answer if you're competing on price.

### The honest summary

**None of the Australian smart-film suppliers I could find publish RCM, SAA or EESS credentials on their websites.** That is a finding in itself: this is an under-regulated corner of the market where most participants are importing on CE certificates that mean nothing here. It is a real commercial risk — and, if you get compliance right, a real differentiator.

---

## How to verify any supplier yourself — free, public, 5 minutes

This is the most useful thing in this document. **The EESS registers are publicly searchable without a login**, and are explicitly intended to be used by retailers and the general public.

| Check | Where |
|---|---|
| Is this supplier a **registered Responsible Supplier**? | `https://equipment.erac.gov.au/Registration/UserSearch.aspx?rr=Responsible&atn=public` |
| Is **this specific transformer/driver** registered? | `https://equipment.erac.gov.au/Registration/EquipmentSearch.aspx?atn=public` |
| NSW: is it an **approved declared article**? | NSW approved electrical articles register (nsw.gov.au) |
| Is the ABN real and active? | ABN Lookup (abr.business.gov.au) |
| Are they a **WFAANZ member**? | wfaanz.org.au member directory |

*Note: EESS was migrating to a new platform from 14 October 2024, so if a URL has moved, start at eess.gov.au → Registration.*

**Do this before you send a purchase order, not after.** If a supplier is not on the Responsible Supplier register and is selling you a mains-powered driver, they are not carrying the compliance and neither are you.

WFAANZ membership is a secondary but useful signal — ~200 installers, manufacturers and distributors, established 1992, with a code of conduct requiring compliance with Australian and New Zealand regulations and standards. They also run WERS For Film, which is the only credible route to energy claims.

---

## Correction to earlier advice — the driver architecture

In the previous document I said "buy film only and source RCM-certified drivers in Australia." **That was too simple, and the difference matters to your sourcing plan.**

PDLC film does not run on standard DC. It requires **48–75V AC RMS at 50Hz to over 1kHz** — a specialised AC square-wave inverter, not a commodity power supply. Off-the-shelf Australian-certified 12V/24V **DC** supplies will not drive PDLC film. So "just buy an Australian driver" is not a shelf purchase.

**But the useful version of that strategy is real, and it's architectural.** The standard commercial design is two-stage: an external DC supply feeds a **DC-to-AC inverter** that generates the AC waveform, with inverter modules accepting wide DC input (typically 9–53V, covering 12/24/48V).

That split is your compliance lever:

- **Stage 1 (mains → low-voltage DC)** is the regulated part. Specify a **commodity Australian-certified DC supply** — these exist in volume with SAA/RCM approval, because every LED and security installation uses them.
- **Stage 2 (DC → AC inverter)** never touches mains. It sits on the ELV side and carries a far lighter regulatory load.

**What to do:** ask each supplier whether their system can be configured as *certified AU DC supply + ELV inverter module*, rather than a single mains-input transformer. Suppliers who design for OEM integration can usually do this. It converts your hardest compliance problem into a catalogue purchase.

If they can only supply an integrated mains transformer, you are back to needing a Level 3 Certificate of Conformity — which is exactly when Model B (buy from someone who already has one) wins.

---

## Supplier compliance questionnaire

Send this to Sketch Australia, Global Smart Film, AI Smart Glass, and the Gauzy partner. The answers will separate real compliance from website marketing faster than any amount of further research.

**Entity and status**
1. Full legal entity name and ABN.
2. Are you the **importer of record** for this product into Australia? If not, who is?
3. Are you a **registered EESS Responsible Supplier**? Provide your registration number.

**Electrical — the driver/transformer**
4. Model number of the transformer/driver supplied with the film.
5. Provide the **Australian or NZ-issued Certificate of Conformity** (not CE, not FCC, not CB).
6. Provide the **EESS equipment registration number**.
7. If supplying into NSW: provide the **NSW approval number** marked on the article.
8. Does the unit carry the **RCM mark**? Photograph of the rating plate.
9. Can the system be configured as **certified AU DC supply + separate ELV inverter**?

**EMC and radio**
10. Provide the **ACMA Declaration of Conformity** and EMC test report.
11. If a wireless remote or WiFi module is included: provide the **AS/NZS 4268** evidence, or the EU RED / FCC **test report** (report, not certificate).

**Film technical data — for AS 1288, thermal stress and NCC**
12. **Total solar absorption** of the film in both on and off states.
13. Film-to-glass **thermal stress compatibility** guidance — which glass types, thicknesses and pane sizes are approved.
14. Confirm in writing: **the film is not certified to AS/NZS 2208** and does not confer Grade A safety glazing status.
15. Do you hold an **NCC Specification 7 group number** (AS 5637.1) for the film-on-glass assembly? If so, provide the test report and the method used (AS ISO 9705 or AS/NZS 3837).
16. Is the film **WERS For Film accredited** / IGDB listed?

**Commercial and consumer law**
17. Full written **warranty terms** — duration for film and for driver separately, defined remedy, claims process.
18. Does your warranty documentation include the **ACL mandatory warranty-against-defects wording**?
19. **Batch/lot numbering** — how is it marked on the roll so I can maintain traceability?
20. Trade/wholesale pricing schedule and volume tiers.

**Scoring:** treat questions **3, 5, 6, 8 and 14** as pass/fail. A supplier who cannot answer those is not carrying the compliance, whatever else they answer well.

---

## Recommendation

1. **Run the ERAC public register search on Sketch Australia today.** It's free and takes minutes, and it's the single fastest way to find out whether the cheapest credible Australian option is real. Their price and transparency are good; the CE/FCC/RoHS claim is the only thing standing between them and a clear recommendation.
2. **Send the questionnaire to all four.** Questions 3, 5, 6, 8 and 14 will eliminate most of the field immediately.
3. **Start on Model B (Australian wholesale)** at AUD $200–450/m². Accept the margin compression as the price of not owning Level 3 certification while you prove the market.
4. **Ask every supplier about the two-stage driver architecture** (question 9). If you find one who supports it, direct import becomes viable much sooner, because the expensive certification problem largely disappears.
5. **Revisit direct import at 2,000–3,000 m²/year**, using the shortlist in the pricing document — by then you'll know the failure modes and the certification spend will amortise.

**If the requirement is genuinely "compliant with everything, price secondary" — go to Gauzy.** They are the only supplier in this research with the manufacturing pedigree, documentation depth and Australian coverage to survive an audit. Everyone cheaper will require you to do compliance work yourself.

---

## Limits of this research

- **I could not verify any supplier's EESS registration** — the ERAC register requires an interactive session against a live database. The URLs above are the verification route; running them is a manual step for you.
- **Absence of published certification is not proof of non-compliance.** Several of these are small businesses with thin websites. The questionnaire, not the website, is the test.
- **Australian wholesale prices are from one published source** (Sketch at $450/m² incl GST). The $200–450 range is my estimate of the wholesale band; trade pricing is typically well below advertised supply-only retail and should be negotiated.
- **The NCC Specification 7 question remains open** and is the item most likely to close a commercial channel. No supplier found publishes a group number. Get a fire engineer's read before pitching commercial fitouts.

---

## Sources

- [Sketch Australia — smart film](https://sketchaustralia.com.au/pages/smart-film)
- [Sketch Australia — smart film product page](https://sketchaustralia.com.au/products/smart-film)
- [AI Smart Glass — Australian SmartFilm® reseller](https://aismartglass.com.au/)
- [Global Smart Film — Australian home for PrivaSee smart window films](https://globalsmartfilm.com/)
- [Gauzy — smart glass Australia](https://www.gauzy.com/switchable-smart-glass-landing-australia/)
- [Gauzy — partners](https://www.gauzy.com/our-partners/)
- [EESS — registration database and public search](https://www.eess.gov.au/registration/eess-registration-database/)
- [ERAC — public equipment registration search](https://equipment.erac.gov.au/Registration/EquipmentSearch.aspx?atn=public)
- [ERAC — public responsible supplier search](https://equipment.erac.gov.au/Registration/UserSearch.aspx?rr=Responsible&atn=public)
- [NSW Government — approved electrical articles register](https://www.nsw.gov.au/legal-and-justice/consumer-rights-and-protection/safety/electrical-safety/approved-electrical-articles-register)
- [WFAANZ — about](https://www.wfaanz.org.au/about/)
- [WFAANZ — WERS For Film](https://www.wfaanz.org.au/wers-for-film/)
- [Access Communications — guide to RCM product compliance (EESS and ACMA)](https://www.accesscomms.com.au/product-compliance/)
- [SAA Approvals — power supply accreditation codes](https://www.saaapprovals.com.au/find-a-lab/accreditation-codes/power-supply/)
- [Microchip AN6205 — smart glass PDLC film driver reference design (PDF)](https://ww1.microchip.com/downloads/aemDocuments/documents/APID/ApplicationNotes/ApplicationNotes/Smart-Glass-PDLC-Driver-DS00006205.pdf)
- [HardwareX — adjustable Micro PDLC driver for smart buildings](https://www.hardware-x.com/article/S2468-0672(25)00026-4/fulltext)
- [Alibaba — PDLC power supply guide, voltage and wattage](https://electronics.alibaba.com/buyingguides/pdlc-power-supply-guide-what-voltage-wattage-you-actually-need)
