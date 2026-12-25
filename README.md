# Inclining-Test Pulse Check for Timing Scarce Home Cooling Hours During Multi-Day Heatwaves

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Human-Centered Technologies](https://unpatentable.org/innovation/?domain=human-centered-technologies)
**Subdomain:** [Behavioral Science Applications](https://unpatentable.org/innovation/?domain=human-centered-technologies&subdomain=behavioral-science-applications)

---

### Why We Invented This Technology
Older people on tight budgets often ration cooling or leave it off in dangerous heat: a June 2025 New York City report attributed 42% of at-home extreme-heat deaths to homes with idle or broken AC, Maricopa County, Arizona counted 111 indoor heat deaths in 2025, and global estimates I recall but did not check in this search put heat deaths at roughly half a million a year, many of them older adults. The problem is newly tractable because a randomised crossover trial in The Lancet Planetary Health (Meade, Kenny and colleagues, September 2026; 18 older adults, 34°C days and 26°C nights for three days) found that cool nights did not fully clear the strain by morning, which gives a measured basis for asking when limited cooling helps most; a 2025 review in Sensors also cites limited evidence that some older people sense heat less and act late. If nothing changes, people will keep relying on how hot they feel and on city-wide alerts (45% of respondents in a November 2026 Queensland study had never heard a heat warning), risking collapse, kidney strain and death at home, though better timing cannot replace a missing or broken cooler and the trial is small and does not itself show which hours are best.

### The Innovation
## Abstract
Naval architects find a ship's hidden stability by shifting a known weight and measuring the heel. This disclosure applies the same logic to a person in a heatwave. The first cooling block an older adult already pays for becomes a known disturbance, and their seated pulse is read before and 45 minutes into it. The fall shows the heat load that cooling can clear. The remainder above a cool-weather baseline shows what may be carried over. These values, with a tide-table-style correction of the public forecast to the person's own room, place the remaining affordable hours. The method uses a pulse device, a room thermometer and existing cooling, and tells users when more cooling is not the answer.

## Background & Prior Work
ISO 9886 defines a thermal component of heart rate, isolated after physical effort ends. Seated recovery-pulse methods (Brouha; Fuller and Smith) and a [heat-stress monitor patent](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/4883063) also use pulse after work. In all of these, *stopping work* is the disturbance. Here the person is already at rest, and *cooling* is the disturbance.

[Meade et al. (2023)](https://ehp.niehs.nih.gov/doi/10.1289/EHP11651) gave adults aged 64–79 two hours of cooling during a nine-hour heat exposure. Later papers put the benefit at about 0.8 °C in core temperature and 10 bpm, with [0.3 °C left one hour after re-exposure](https://utoronto.scholaris.ca/server/api/core/bitstreams/999a7998-faa3-47bd-8c7a-6b4fcbf17077/content). That work shows cooling fades quickly. It does not use the response to schedule an individual's next hours.

## Competitive Landscape & Strategic Edge
Smart thermostats optimise room temperature and price but do not observe the occupant's strain. Occupational wearables estimate strain in active workers and usually trigger rest breaks. Heat-health alerts describe a region, not a top-floor bedroom that peaks hours after the street does. Each owner sees one part: the weather agency has the forecast, the utility has the bill and the health service has the patient. The shared blind spot is treating cooling only as a treatment, when its onset is also a free measurement. The advantage is a decision the household can own, using equipment it may already have, with a short record that any nurse, relative or outreach worker can interpret.

## Core Concept
**1. Baseline.** On three cool days (room below 25 °C), the person sits for 10 minutes and records pulse with an automatic upper-arm blood-pressure monitor or a validated wristband. Each reading is the mean of three measurements over about three minutes. The three-day mean is P_base. The same device, chair and posture are used throughout.

**2. The cooling test.** If the room is cool at waking, no test is needed: waking seated pulse minus P_base directly gives the carried remainder. If the room is still above about 28 °C, the test runs during the first cooling block:

- Sit for 10 minutes with cooling off, at least an hour after a meal, caffeine or exertion. Repeat readings until two agree within 3 bpm. Their mean is P0.
- Start cooling in the smallest closed room, seated within about 2 m of the outlet. Stay seated and drink as usual.
- Read again at 45 minutes (P45). The test is valid only if air at the chair has fallen by at least 4 °C.

Two numbers result:

- **Drop:** D = P0 − P45, the load cooling is clearing.
- **Remainder:** R = P45 − P_base, what cooling has not yet cleared.

Assuming a standard deviation of 1.5 bpm per averaged reading, a paired difference has a standard deviation of about 2.1 bpm. A 4 bpm drop is therefore about 1.9 standard deviations. The remainder uses a wider 6 bpm threshold because it spans different days. Both are starting estimates requiring validation.

| | R below 6 | R 6 or more |
|---|---|---|
| **D 4 or more** | **Clearing.** Use planned one-hour blocks. | **Clearing slowly.** Extend 45 minutes, then reread. |
| **D below 4** | **Low load.** Stop if comfortable; save hours for the forecast peak. | **Not clearing.** Keep cooling, reread in 45 minutes. |

The reread separates two causes that a single test cannot. If R falls by at least 3 bpm, the load is clearing slowly and cooling should continue. If it does not, the excess may reflect dehydration, infection, medication or cardiac strain, so the card says to call a health line. This is the key inversion: failure to respond to cooling prompts care, not merely more electricity.

**3. Room correction.** Tide tables publish predictions for a standard port, and sailors apply time and height differences for a secondary port. Here the public hourly forecast is the standard port and the bedroom is the secondary port. A thermometer logs three days of uncooled hours, fitting:

T_room(t) = M + o + k·[T_out(t − L) − M]

M is the 72-hour outdoor mean, o an offset for sun and internal heat, k the amplitude ratio and L the lag. Search L from 0 to 12 hours in one-hour steps, fitting k and o by least squares. Refit when window or shading habits change. Convert the result to apparent temperature, A = T_room + 0.33e − 4, where e is vapour pressure in hPa and air is still.

**4. Strain model.** Let X be pulse excess over baseline, in bpm. For half-hour steps:

X_next = X* + (X − X*)·exp(−0.5/τ)

- In heat, X* = g·max(0, A − 26) and τ = τ_w. During effective cooling, X* = 0 and τ = τ_c.
- Personal gain: g = (P0 − P_base)/(A_room − 26), used after at least three hours in the warm room. Default 1 bpm/°C; limits 0.5–3.
- Clearing time: τ_c = 0.75/ln[(D + R)/R] hours, with R floored at 1 bpm and τ_c limited to 0.5–3. If D is zero or negative, use 3.
- Rebound time: τ_w defaults to 1 hour. This is inferred from the published fade from 0.8 to 0.3 °C in one hour, since −1/ln(0.375) ≈ 1.0. An optional reading one hour after cooling can refine it, averaged over several days.

**5. Placing the hours.** The user enters affordable hours H. Software enumerates schedules of up to three blocks, each at least one hour with gaps of at least one hour, over the next 24 hours in half-hour slots. It chooses the schedule with the shortest *continuous* stretch above X = 6 bpm. Ties go to the lowest summed squared excess. For H = 4 there are at most about 100,000 schedules, which is manageable on a basic phone. Overnight blocks use the cooler's built-in timer. The first criterion echoes seafarer rest rules, which limit unbroken duty as well as total hours.

**Worked example.** P_base = 66, P0 = 74, P45 = 69 and A_room = 33 °C. Then D = 5, R = 3, g ≈ 1.1 and τ_c ≈ 0.76 h, so the result is "clearing". Take an eight-hour hot spell with X* = 10 and three cooling hours left. One central three-hour block leaves stretches of about 2.2 hours above the limit. Three spaced one-hour blocks cut the longest stretch to about 1.1 hours. Total time below the limit barely changes (about 3.5 versus 3.7 hours), so the gain is in timing, not extra cooling.

**6. Safety rules.** The plan is a minimum, never a cap. Feeling hot or unwell always justifies cooling immediately; feeling fine never cancels a planned block. Confusion, collapse or very hot skin means calling emergency services. If the affordable hours cannot keep the longest stretch below three hours (a provisional limit), the card directs the person to a cooler place or assistance.

**Embodiments.** The primary version is a phone app that prints a one-page card. A paper version uses the four-box table plus a locally printed list of room-peak times by lag. An optional version controls a smart air conditioner. It risks failed restarts and unnoticed faults, so it must confirm the room actually cooled.

## Physics & Logical Feasibility
A 70 kg body stores roughly 243 kJ/°C (3.47 kJ/kg·°C). Clearing 0.5 °C takes about 122 kJ, or 51 minutes at an assumed 40 W net loss, so a 45-minute test is plausibly long enough to show a response. A 1.5 kW cooler delivering about 1.1 kW of sensible cooling, against roughly 180 W/°C of surface convection, could lower room air by about 6 °C before infiltration. The 4 °C validity check is therefore achievable in a small closed room.

Early pulse change partly reflects skin cooling rather than core cooling. Results are therefore never converted to core temperature. The method assumes a pulse that responds normally to heat. People with pacemakers, atrial fibrillation or rate-limiting drugs such as beta-blockers should use only the room correction and default timing.

## Implementation Readiness & Key Constraints
All hardware exists. A human team could follow this roadmap:

- **Months 0–3:** build the app and card; test wording with older adults (about $35,000).
- **Months 3–9:** run an ethics-approved, supervised study of about 20–30 older adults, comparing D and R with core temperature (about $40,000 with a university partner that already has a heat chamber).
- **Months 9–12:** regulatory advice, translation and a small home pilot (about $20,000).

The estimated total is $95,000. The main dependencies are chamber access, seasonal timing and hourly forecast data, which some national services publish openly. The hardest constraint is measurement discipline: a missed settling period or changed chair could mimic a real signal. The app should therefore reject invalid tests and fall back to default timing.

## Utility & Purpose
The method answers two practical questions: "Is my body still carrying yesterday?" and "When should I use today's hours?" Its first users are older people living alone in homes that stay hot overnight, with one room cooler and a tight budget. Caregivers, community nurses, housing associations and heat-line staff can read the same three values: drop, remainder and next cooling time. Because the test takes place inside cooling already planned, it adds little or no energy cost. A 0.5 kW unit running four hours uses about 2 kWh, or roughly $0.34 at an assumed $0.17/kWh. Showing that figure may also correct exaggerated fears about the bill.

## Potential Applications & Impact
Nearer uses include cooling centres, where arrival and 45-minute readings could identify visitors who are not recovering before they leave. Care homes could prioritise residents when only some rooms are cooled. Utilities could time bill credits to room peaks rather than outdoor peaks, without receiving pulse data.

For researchers, the paired reading offers a low-cost way to study day-to-day carry-over outside laboratories, where individual response is hard to observe. The broader principle is to treat a protective action as a diagnostic test of the person receiving it. It could extend to warming rooms in cold spells or recovery breaks for outdoor workers, each with separate validation. If successful, heat advice could move from regional warnings towards decisions based on a person's measured response.

## Market/Adoption Feasibility (If Applicable)
Estimated equipment cost is $10–15 for a logging thermometer and $25–40 for a pulse-reading blood-pressure monitor, which many older adults already own. Software running costs are small because calculations happen on the phone. Distribution can use existing channels: pharmacies, ageing services, energy-assistance enrolment and pre-summer health visits. The household owns the daily decision, while a local ageing or health organisation owns baseline setup and support. The main barriers are limited digital confidence, fear of bills, homes without any cooling and uncertainty over who pays for setup. The paper card addresses the first; assistance programmes must address the others.

## Risk & Counterarguments
The greatest danger is false reassurance: a normal pulse does not rule out heat illness. Minimum-not-cap wording, symptom overrides and medication exclusions reduce this risk but do not remove it. Pulse also responds to pain, anxiety, illness and time of day, so R is a warning sign, not a diagnosis. Critics may say that everyone should simply cool longer. That is right where affordable, and the tool must never justify withholding assistance. Patient-specific advice of this kind will probably be regulated as medical-device software in many jurisdictions, so early regulatory advice is essential. Pulse data should stay on the device unless the user chooses to share it.

## Open Questions & Future Research Directions
How closely do D and R track core temperature and hydration in older adults at rest? Does R rise over successive hot days, and does it predict symptoms? What thresholds suit different ages, sexes, conditions and medicines? Is 45 minutes better than 30 or 60? Do shorter unbroken stretches above the limit improve health, or only pulse? Trials should compare the schedule with an equal number of self-chosen hours. Later work could test fans with skin wetting as the disturbance where conditions suit, or cooled rooms outside the home, and develop a non-pulse measure for people on rate-limiting drugs.

## Novelty Threshold Justification
**Medium Novelty:** a cross-domain synthesis with a distinct central mechanism. The closest art is ISO 9886 and recovery-pulse monitoring, including [US 4,883,063](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/4883063), plus the [cooling-centre trial](https://ehp.niehs.nih.gov/doi/10.1289/EHP11651). Pulse-based strain estimation, building lag and constrained scheduling are individually known and not claimed as new. What appears new is the combination of (a) using the onset of an affordable cooling block as a calibrated test on a resting person, (b) splitting the response into cleared and uncleared parts, (c) sending non-response to care, and (d) using the fitted response to place the remaining hours. Three searches found no disclosure of this combination, but they are not a full patent clearance.

## References & Prior Art Checks
- Meade et al. (2023), *Environmental Health Perspectives* 131(6):067003: [article](https://ehp.niehs.nih.gov/doi/10.1289/EHP11651)
- Older-adult cooling biomarker draft: [University of Toronto](https://utoronto.scholaris.ca/server/api/core/bitstreams/999a7998-faa3-47bd-8c7a-6b4fcbf17077/content)
- ISO 9886: [1992 sample](https://cdn.standards.iteh.ai/samples/17767/18eee33a222e4932a20c9e17f0cd5be6/ISO-9886-1992.pdf)
- Recovery-pulse review: [EPRI](https://restservice.epri.com/publicdownload/000000003002013946/0/Product)
- From recall: IMO 2008 Intact Stability Code (inclining test); STCW rest-hour rules; Steadman apparent temperature.

**Prior art searched** (search excerpts reviewed, not full texts):
1. "patent heart rate drop during air conditioning cooling period used to estimate residual heat strain and schedule limited cooling hours older adults heatwave". Used: Meade et al.; Toronto draft; [Phoenix cooling-centre study](https://iopscience.iop.org/article/10.1088/2752-5309/ae050f), source of the 0.8 °C and 10 bpm summary.
2. "brief cooling centre exposure older adults core temperature heart rate rebound after return to heat Meade Kenny Environmental Health Perspectives". Used: the same sources.
3. "recovery heart rate method heat strain thermal component of heart rate ISO 9886 seated recovery Brouha residual cumulative heat strain cooling test wearable". Used: ISO 9886; EPRI review; US 4,883,063.

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/inclining-test-pulse-check-for-timing-scarce-home-cooling-hours-during-multi-day-heatwaves)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-inclining-test-pulse-check-for-timing-scarce-home-cooling-hours-during-multi-day-heatwaves)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-inclining-test-pulse-check-for-timing-scarce-home-cooling-hours-during-multi-day-heatwaves)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Inclining-Test-Pulse-Check-for-Timing-Scarce-Home-Cooling-Hours-During-Multi-Day-Heatwaves.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Implementation-Guide-Inclining-Test-Pulse-Check-for-Timing-Scarce-Home-Cooling-Hours-During.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Industry-Impact-Report-Inclining-Test-Pulse-Check-for-Timing-Scarce-Home-Cooling-Hours-Duri.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/69mUragfmYtI7ZKfunP-Dby2I3Z3tGDTFmiEBWb3p5U)
- [View Implementation Guide on Arweave](https://arweave.net/Sn42io7EyVo66Y0sVsYPzAI5ZcTd4ds6W_jocMIXyqI)

**Suggested Citation:**
> Unpatentable.org (2026). *Inclining-Test Pulse Check for Timing Scarce Home Cooling Hours During Multi-Day Heatwaves.* Defensive Publication Series.
> https://unpatentable.org/innovation/inclining-test-pulse-check-for-timing-scarce-home-cooling-hours-during-multi-day-heatwaves

---

```json
{
  "domain": "Human-Centered Technologies",
  "subdomain": "Behavioral Science Applications",
  "published": "2026-12-25",
  "arweave_main_tx": "69mUragfmYtI7ZKfunP-Dby2I3Z3tGDTFmiEBWb3p5U",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "Sn42io7EyVo66Y0sVsYPzAI5ZcTd4ds6W_jocMIXyqI",
  "value_unlocked": "$1.1B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
