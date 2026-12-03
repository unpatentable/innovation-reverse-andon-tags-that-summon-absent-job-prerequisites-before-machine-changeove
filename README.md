# Reverse Andon Tags That Summon Absent Job Prerequisites Before Machine Changeover

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Manufacturing & Robotics](https://unpatentable.org/innovation/?domain=manufacturing-robotics)
**Subdomain:** [Production Scheduling](https://unpatentable.org/innovation/?domain=manufacturing-robotics&subdomain=production-scheduling)

---

### Why We Invented This Technology
This is the job that is on the schedule but cannot actually start. In small and mid-size factories, an operator or setter walks up to a machine for the next job and finds one prerequisite missing: the material is not cut, the fixture is still on another machine, the gauge is out for calibration, the program is unproven, or the first-article sign-off has not happened. The schedule tracks machine time but not whether the job's physical kit is complete, so each miss costs roughly 10-30 minutes of hunting plus a rushed reshuffle by the planner. My unsearched estimate is that this touches tens of millions of operators, setters and planners in high-mix shops (not billions), typically once or more per shift. If nothing changes, the cost stays as idle machines, late orders, overtime and daily stress for workers who get blamed for delays they could not see coming.

### The Innovation
## Abstract
Conventional andon lets a stopped machine call for help. This concept inverts it. Every prerequisite container of a queued job (material, tooling, fixture, gauge, program media, signed traveler) carries a low-cost tag that flashes the calling machine's colour wherever it currently sits. It does so at its own latest recoverable moment, when the running job's remaining time equals that item's learned retrieval time. A 125 kHz dock field proves physical presence at the machine, and a six-segment mast shows the next kit's state at a glance. The logic is a bow tie whose knot is moved upstream of changeover, with lost time attributed to custody at the horizon. Unstartable jobs therefore surface while the machine is still running.

## Background & Prior Work
Lean and Theory of Constraints practice already prescribe staging: Shingo's SMED external setup and Ronen's "complete kit" rule forbid starting work without everything present. Existing products cover separate pieces:
- **Dispatch gating:** MES kit-readiness gates and "next truly ready job" queues (SG Systems), and start interlocks on unconfirmed kits (Connect981).
- **Presence sensing:** RFID arrival detection of tagged carts and fixtures (FactorySense).
- **Tag signalling:** RTLS tags whose LED or buzzer fires on zone or dwell rules (Noccela), and a tool locator that lights an indicator on a master device for out-of-range tools (US 9,082,281).

Four gaps remain:
- Readiness is a database state or a single fixed checkpoint.
- Alerts appear at the machine or on a screen, never where the missing object is.
- Alert lead time is tied neither to each item's actual retrieval time nor to the running job's live remaining time.
- Nobody is structurally answerable for the gap.

None of the retrieved sources combines these elements.

## Competitive Landscape & Strategic Edge
MES and scheduling suites (Siemens Opcenter, MachineMetrics, SG Systems), RTLS vendors (Noccela, Ubisense, Zebra) and crib tool-management systems each own one slice: schedule, location, or inventory. Their shared blind spot is equating "available in the system" with "physically at the spindle". They also display absence at the one place the absent object cannot be seen. The edge here is architectural economy. A standalone set of masts, zone posts, reusable tags and one hub delivers startability assurance without ERP integration. That makes it deployable in small job shops that cannot fund MES projects, while open publication keeps the timing rule and attribution logic free for any vendor to embed.

## Core Concept
**Hardware.** The system has four elements.
1. **Kit tags.** Reusable coin-cell tags are fixed to prerequisite *containers*: material tote or pallet, tool cart, fixture, gauge case, program media and the job traveler. Each has a BLE system-on-chip (connectable advertising every 10 s), a 125 kHz low-frequency (LF) wake-up receiver with field-strength readout, an RGB LED, a piezo sounder and an NFC interface.
2. **Machine masts.** Each mains-powered mast has an LF loop emitter that sends the machine's zone ID once per second in a hub-assigned time slot. It also has a BLE central radio, a cycle input (MTConnect or OPC UA part count, or a door-switch or spindle-current sensor), a machine-identity colour lamp and a six-segment bar with one segment per prerequisite class.
3. **Zone posts.** Holding areas (stores, crib, gauge room, QA desk, programming office) each get an LF emitter, a BLE radio and an RGB lamp.
4. **Hub.** A single-board computer holds each machine's queue, entered on a tablet or imported as CSV.

**Binding.** At job release a 32-bit kit serial K is issued with a 6-bit requirement mask.
- Each container tag is NFC-tapped to store {K, class c, index i of n}. The person filling the container taps a badge, attesting its contents.
- Shared items, such as a gauge serving several kits, store up to eight serials.
- Sign-off is made physical. The approver taps the traveler tag, writing an HMAC over K and the drawing revision under the approver's key. The traveler then advertises a sign-off bit.
- Program presence is read from controller memory (program ID and checksum) where connectivity exists, and otherwise from tagged media at the dock.

**Timing rule.** For machine m running quantity Q with q pieces complete, the remaining run is R = (Q − q)·ĉ, where ĉ is an exponentially weighted mean cycle time (α ≈ 0.2). Non-cyclic jobs use planned minus elapsed duration. The kit at queue position j has time-to-start T_j = R + Σ_{k<j}(D_k + S_k), with D the planned run and S the changeover time.

For each required item x in custody zone z, the hub keeps ρ_x, the 90th percentile of the last 50 observed summons-to-dock times for (class, z→m). Starting defaults are assumptions: gauge 10 min, tooling and fixture 15, program 20, material 30, sign-off 60. The item's latest recoverable moment arrives when

T_j ≤ ρ_x + μ, with μ = max(2 min, 0.25·ρ_x).

If x is not in zone m at that instant, the nearest post opens a brief BLE connection and writes a due notice {machine colour, countdown}. Three things then happen:
- The tag flashes that colour at 1 Hz and chirps every 10 s. It runs the countdown locally, so the signal persists out of radio range.
- The custody zone's post lights the same colour.
- The mast segment for class c blinks.

Caller, holder and object share one colour, so anyone anywhere can see who owes what to whom. A missing sign-off summons the approver's zone post directly.

**Presence proof.** A tag is "at machine m" only while its LF receiver decodes m's zone ID as the strongest field in three consecutive frames. Dock radius is set to 1.5–3 m by coil current. Presence is continuous. A proven item carried out of the dock while T_j ≤ ρ_x + μ alarms immediately, which covers the borrowed-gauge case. A tag silent for more than 60 s is treated as absent, so failures are visible. A kit is proven when every masked class, and all n items of each, is present. The mast bar then shows solid.

**Bow-tie mapping.**
- **Top event:** changeover reached with an unproven kit.
- **Threat lines:** the six prerequisite classes. Each preventive barrier is the timed summons plus presence proof, tested at its own horizon. The top event is in effect rehearsed while the machine is still cutting, when it costs no machine time.
- **Escalation factors:** item departure and shared-item chains. At sequencing time the hub flags any shared item whose release time at one machine plus ρ exceeds its due time at another.
- **Recovery barriers:**
  1. *Alternate proving.* Non-shared items of the position-2 kit are summoned against T_1 rather than T_2, so a second proven kit normally exists at changeover.
  2. *Promotion.* When T_1 ≤ F (freeze window, default 5 min) and kit 1 is unproven, the hub promotes the highest-priority proven kit within the planner's permitted swap set. The mast displays it.
  3. *Attribution*, described next.

**Accountability.** Every summons writes a ledger record {K, c, item, custody zone at horizon, summons time, arrival time, machine minutes lost}. Lost minutes are attributed to the zone holding the item at its latest recoverable moment. Custody, not department, defines answerability. The same records update ρ, so a slow-responding zone is automatically summoned earlier. This negative feedback drives changeover-time incidents toward zero. Each zone's ρ trend and summons-met fraction serve as its barrier-health metric.

## Physics & Logical Feasibility
At 125 kHz the wavelength is about 2.4 km, so docks lie deep in the near field (r ≪ λ/2π ≈ 380 m). A loop's magnetic field there decays roughly as 1/r³. A tag twice as far from a neighbouring emitter therefore sees about 18 dB less field, which makes strongest-field assignment workable for machines 2–4 m apart. Automotive passive keyless entry uses the same principle. LF fields suffer little multipath compared with 2.4 GHz signal strength.

The energy figures are estimates:
- LF wake-up receivers draw single-digit microamps (vendor-datasheet class).
- One BLE advertising event costs roughly 10–20 µC, or 1–2 µA at a 10 s interval.
- Idle draw under 10 µA gives more than two years on a 220 mAh CR2032.
- A 15-minute summons (20 ms, 5 mA flashes at 1 Hz) uses about 0.025 mAh.

Notice latency of 10–20 s is negligible against minute-scale horizons. The design assumes ferrite-rod tag coils with 5–10 mm standoff from steel, an estimable R, and correct requirement masks.

## Implementation Readiness & Key Constraints
- **Months 0–6:** prototype tags, masts and posts from off-the-shelf BLE SoCs, LF wake-up receiver ICs and keyless-entry-class LF drivers, and write the hub software.
- **Months 6–12:** pilot on a 5–10 machine cell, calibrating dock radii, default ρ values and freeze windows.
- **Months 12–24:** design for manufacture, IP67 potting, radio certification (FCC Part 15, ETSI), open firmware release and multi-plant pilots.

Estimated development cost is $3–8M, far below the ceiling.

Key challenges:
- LF detuning on steel fixtures.
- Coolant and chip ingress.
- Time-slot coordination of adjacent LF emitters.
- Sounder audibility in loud shops (the LED is primary).
- Tag attachment and rebinding discipline.
- Requirement-mask quality.
- Cycle sensing on legacy machines without controller connectivity.

## Utility & Purpose
The problem is the 10–30 minute loss (the brief's estimate) when a scheduled job proves unstartable at changeover because something is not physically at the machine. The system converts that hidden state into a visible one early enough to act. The mast answers "can the next job start?" from the aisle. The flashing item and its lit zone answer "what is missing, where is it, and who holds it?" Beneficiaries are operators, setters, crib and stores staff, planners and small-shop owners. Immediate use cases are CNC job shops, injection moulding, press shops, electronics assembly changeovers and maintenance work orders.

## Potential Applications & Impact
The same latest-recoverable-moment summons applies wherever a scheduled event needs several physical preconditions to converge:
- Operating-theatre instrument sets.
- Aircraft maintenance task cards.
- Construction crane lifts.
- Laboratory batch starts.

In manufacturing research, the ledger yields an empirical retrieval-time distribution per class and custody zone. Schedulers currently lack this dataset. It lets finite-capacity scheduling algorithms model prerequisite logistics explicitly instead of assuming availability.

The possible longer-term effects are untested expectations:
- Planners may stop padding queues with early releases, lowering work-in-process.
- Shared gauges and fixtures may be sequenced as constrained resources.
- Changeover-reduction programmes gain a measured baseline for external setup.

An open specification would let MES and RTLS vendors interoperate on a common tag payload and timing rule.

## Market/Adoption Feasibility (If Applicable)
Hardware costs are estimates: tags $6–12, masts $300–600, zone posts $150–300, hub about $100. A 50-machine shop with 1,000 tags and ten posts would spend roughly $30–40k. Tagging containers rather than individual tools keeps tag counts to three to eight per kit, and tags are reused. Because the hub accepts a manually ordered queue, adoption does not depend on ERP or MES integration. Connectors can follow. Barriers are binding discipline, change management around visible attribution, and LF site tuning. Enabling factors are commodity BLE SoCs with built-in NFC, mature LF wake-up receivers and the MTConnect and OPC UA standards.

## Risk & Counterarguments
- **Container versus contents.** A tag proves a container is present, not that its contents are correct. Badge attestation mitigates this but does not eliminate it.
- **Detached tags.** A tag left at a dock yields false readiness. Tamper-evident mounts and attestation audits are needed.
- **Unstable R.** Abrupt changes in R (scrap, cancelled quantities) can outrun horizons. Alternate proving covers this only when a second kit is provable.
- **No alternate.** When no alternate exists the top event still occurs, so "complete elimination" is a design target, not a guarantee.
- **Alarm fatigue.** This is plausible if ρ defaults are poor.
- **Privacy and labour relations.** Attribution could be misused punitively. Records therefore attach to zones, and badge data require GDPR and works-council treatment.
- **Compliance.** LF emitters must meet regional emission limits.

## Open Questions & Future Research Directions
- What dock radius and emitter layout give reliable discrimination in dense cells with large steel masses?
- How should the quantile and margin be set to minimise the sum of early-staging congestion and late arrivals, and should they vary with job priority?
- Can shared-item custody chains be solved jointly with sequencing instead of merely flagged?
- Would passive UHF tags plus a separate pick-light suffice for low-value containers?
- How should content attestation be strengthened, for example by weight or tool-presetter data?
- Do zone-level attribution and self-lengthening horizons improve behaviour or encourage hoarding at docks?

Controlled pilots are needed. No field results are claimed.

## Novelty Threshold Justification
**Medium Novelty.** Components are known: kit-readiness dispatch gates ([SG Systems](https://sgsystemsglobal.com/glossary/kitting-readiness-checks/)), RFID arrival detection ([FactorySense](https://www.getfactorysense.com/solutions/rfid-work-in-process)), remotely triggered tag LEDs ([Noccela](https://noccela.com/technology/)) and master-device missing-tool indicators ([US 9,082,281](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/9082281)). Three elements appear new relative to these:
- A summons emitted by the absent prerequisite at its own location, colour-matched to caller and custody zone.
- Triggering at a per-item latest recoverable moment, computed from the running job's live remaining time and a learned retrieval-time quantile.
- Custody-at-horizon attribution that feeds back into that quantile, with alternate-kit proving as the bow tie's recovery barrier.

Three searches found no source combining these. The search was limited and is not exhaustive.

## References & Prior Art Checks
From recall:
- Shingo, S., *A Revolution in Manufacturing: The SMED System* (1985).
- Ronen, B., "The complete kit concept," *International Journal of Production Research* (1992).
- CCPS/Energy Institute, *Bow Ties in Risk Management* (2018).
- MTConnect and OPC UA standards.

Found by search:
- [SG Systems, kitting readiness checks](https://sgsystemsglobal.com/glossary/kitting-readiness-checks/)
- [SG Systems, job queue](https://sgsystemsglobal.com/glossary/job-queue-mes-scheduling-dispatching/)
- [Connect981, MES and kitting FAQ](https://connect981.com/faqs/how-can-mes-help-prevent-parts-from-going-missing-in-kitting-areas)
- [FactorySense, RFID WIP tracking](https://www.getfactorysense.com/solutions/rfid-work-in-process)
- [MachineMetrics, MES operator guide](https://docs.machinemetrics.com/docs/product-guides/mes/mes-operator-guide/)
- [Noccela, RTLS technology](https://noccela.com/technology/)
- [US 9,082,281, Tool locator device and system](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/9082281)
- [US 11,847,517, Asset tag for restocking and asset tracking](https://patents.justia.com/patent/11847517)

**Prior art searched:**
1. "patent asset tag LED flashes or beeps when tool, fixture or gauge is required for next scheduled job but not detected at machine workstation before changeover". Used: US 9,082,281 and US 11,847,517.
2. "MES "full kit" OR "kit readiness" check RFID presence at machine before job start, alert based on remaining run time of current job, resequence to ready job". Used: SG Systems (two pages), Connect981, FactorySense, MachineMetrics.
3. "RTLS tag on missing fixture or material lights up at its current location to summon it to machine, alert lead time equal to retrieval time, "andon" pre-emptive before changeover, setup readiness". Used: Noccela.

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/reverse-andon-tags-that-summon-absent-job-prerequisites-before-machine-changeover)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-reverse-andon-tags-that-summon-absent-job-prerequisites-before-machine-changeover)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-reverse-andon-tags-that-summon-absent-job-prerequisites-before-machine-changeover)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Reverse-Andon-Tags-That-Summon-Absent-Job-Prerequisites-Before-Machine-Changeover.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Implementation-Guide-Reverse-Andon-Tags-That-Summon-Absent-Job-Prerequisites-Before-Machine.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Industry-Impact-Report-Reverse-Andon-Tags-That-Summon-Absent-Job-Prerequisites-Before-Machi.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/IwqMfjApdnYJCtHqtOivP7r9LZlngmESVtzU5ZV4n0c)
- [View Implementation Guide on Arweave](https://arweave.net/xStYQDwegMg-kx7Yc6Mc_ZQ_jyW9OhKwndAxKfGcc9k)

**Suggested Citation:**
> Unpatentable.org (2026). *Reverse Andon Tags That Summon Absent Job Prerequisites Before Machine Changeover.* Defensive Publication Series.
> https://unpatentable.org/innovation/reverse-andon-tags-that-summon-absent-job-prerequisites-before-machine-changeover

---

```json
{
  "domain": "Manufacturing & Robotics",
  "subdomain": "Production Scheduling",
  "published": "2026-12-03",
  "arweave_main_tx": "IwqMfjApdnYJCtHqtOivP7r9LZlngmESVtzU5ZV4n0c",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "xStYQDwegMg-kx7Yc6Mc_ZQ_jyW9OhKwndAxKfGcc9k",
  "value_unlocked": "$40B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
