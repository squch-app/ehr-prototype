# ThriveNPs — Simplified Mechanism Diagrams
## Psychopharmacology Mastery

---

**© ThriveNPs — Psychopharmacology Mastery Course**
*See the mechanism. Understand the medicine.*

---

## How to Use This Document

- **Learn the "why":** Each diagram explains not just what a drug does, but why that mechanism leads to the clinical effects you see in your patients.
- **Two versions per diagram:** Use the Markdown/ASCII version to study anywhere (paste into notes, print it). Hand the Designer Blueprint to a graphic designer or use it yourself in Canva/Figma to create visual aids.
- **Mechanism-to-symptom mapping:** Use the mapping tables to connect receptor actions to clinical outcomes — this is where pharmacology becomes prescribing logic.
- **Memory anchors:** The analogy-based anchors at the end are designed to stick. Use them on rounds, in study groups, and when explaining meds to patients.
- **Build on it:** Add your own annotations, draw on diagrams, connect concepts across pages. This is a scaffold, not a ceiling.
- **Pair with other ThriveNPs resources:** Cross-reference with the Master Medication Charts for dosing details and the Side Effect Comparison Tables for head-to-head profiles.

---

## Safety Disclaimer

This document is an educational resource for PMHNP students and clinicians. Mechanism diagrams are simplified for learning purposes and do not capture every pharmacological nuance. Clinical decisions should always be based on current prescribing references, patient-specific factors, and your supervising/collaborating provider's guidance. Verify with your clinic policy / current guideline.

---

---

# DIAGRAM 1: REUPTAKE INHIBITION vs. RECEPTOR ANTAGONISM vs. PARTIAL AGONISM

---

## Markdown/ASCII Diagram

```
THE THREE CORE MECHANISMS OF PSYCHOTROPIC DRUGS
═══════════════════════════════════════════════

1) REUPTAKE INHIBITION (SSRIs, SNRIs, TCAs, Bupropion)
   ─────────────────────────────────────────────────────

   PRESYNAPTIC          SYNAPSE              POSTSYNAPTIC
   NEURON                                    NEURON
   ┌─────────┐                              ┌─────────┐
   │         │    ○ ○ ○ ○ ○                 │         │
   │  Makes  │──→ ○ ○ ○ ○ ○ ──→ Receptor ──│ Signal! │
   │  neuro- │    ○ ○ ○ ○ ○                 │         │
   │transmit.│                               └─────────┘
   │         │
   │  ┌───┐  │  ← Reuptake pump normally
   │  │ X │  │     vacuums neurotransmitter
   │  │ X │  │     back into the presynaptic
   │  │ X │  │     neuron (recycling)
   │  └───┘  │
   └─────────┘

   DRUG BLOCKS THE PUMP:
   ┌─────────┐                              ┌─────────┐
   │         │    ○ ○ ○ ○ ○ ○ ○ ○           │         │
   │  Makes  │──→ ○ ○ ○ ○ ○ ○ ○ ○ ──→───── │ MORE    │
   │  neuro- │    ○ ○ ○ ○ ○ ○ ○ ○           │ SIGNAL! │
   │transmit.│                               │         │
   │         │                               └─────────┘
   │  ┌───┐  │
   │  │🚫│  │  ← DRUG blocks reuptake pump
   │  │🚫│  │     → neurotransmitter stays
   │  └───┘  │       in the synapse longer
   └─────────┘       → stronger signal

   RESULT: More neurotransmitter available in the synapse.
   ● SSRIs block 5-HT (serotonin) pump
   ● SNRIs block 5-HT + NE pumps
   ● TCAs block 5-HT + NE pumps (+ hit other receptors)
   ● Bupropion blocks NE + DA pumps

───────────────────────────────────────────────

2) RECEPTOR ANTAGONISM (Mirtazapine, Trazodone, Antipsychotics)
   ─────────────────────────────────────────────────────────────

   Receptor antagonism = blocking a receptor so
   the natural neurotransmitter CAN'T activate it.

   WITHOUT DRUG:                  WITH DRUG (ANTAGONIST):

   Neurotransmitter               Neurotransmitter
        ○                              ○
        │                              │
        ▼                              ▼
   ┌─────────┐                    ┌─────────┐
   │ Receptor│ → Signal           │ XX DRUG │ → NO Signal
   │  OPEN   │   fires            │ BLOCKS  │   (receptor
   └─────────┘                    └─────────┘    occupied)

   CLINICAL EXAMPLES:
   ● Antipsychotics block D2 → reduces dopamine signaling
     (controls psychosis but also causes EPS)
   ● Mirtazapine blocks alpha-2 autoreceptors → RELEASES
     more NE and 5-HT (blocking the "brake" = more gas)
   ● Trazodone blocks 5-HT2A → promotes sleep/reduces
     anxiety without reuptake blockade at low doses

───────────────────────────────────────────────

3) PARTIAL AGONISM (Aripiprazole, Brexpiprazole, Cariprazine, Buspirone)
   ──────────────────────────────────────────────────────────────────────

   FULL AGONIST:     PARTIAL AGONIST:     ANTAGONIST:
   (natural NT)      (drug)               (blocker)

     ○ 100%            ○ ~30-60%            ○ 0%
     ████████           ████
     ████████           ████
     ████████           ████                 ░░░░░░░░
     ████████           ████                 ░░░░░░░░
   ──────────         ──────────           ──────────
    Receptor           Receptor             Receptor
    FULL fire          PARTIAL fire         NO fire

   WHY THIS MATTERS:

   SCENARIO A: Too much dopamine (psychosis)
   ┌──────────────────────────────────────────┐
   │  DA level: ████████████████ (HIGH)       │
   │  Partial agonist occupies receptor but   │
   │  only fires at 30-60% → NET DECREASE     │
   │  ████████████████ → ████████             │
   │  Result: Reduces psychotic symptoms      │
   └──────────────────────────────────────────┘

   SCENARIO B: Too little dopamine (negative sx)
   ┌──────────────────────────────────────────┐
   │  DA level: ████ (LOW)                    │
   │  Partial agonist fires at 30-60%         │
   │  ████ → ████████                         │
   │  Result: Boosts low-tone DA circuits     │
   │  (may help negative/cognitive symptoms)  │
   └──────────────────────────────────────────┘

   ANALOGY: A thermostat, not an on/off switch.
```

## Designer Blueprint

**Layout:** Horizontal three-panel layout, each panel ~4" wide.
**Panel 1 — Reuptake Inhibition:** Draw a synapse (two neurons facing each other with a gap). Show neurotransmitter dots floating in the gap. Arrow showing a "pump" on the presynaptic side with a red "X" over it (drug blocking). Use ThriveNPs Primary Pink (#E83088) for the blocked pump. Label: "Drug blocks the recycling pump → more neurotransmitter stays active."
**Panel 2 — Receptor Antagonism:** Draw a receptor shaped like a lock, with a drug molecule shaped like a broken key filling the lock. Natural neurotransmitter hovering above, unable to bind. Use ThriveNPs Primary Purple (#6848C8) for the drug molecule. Label: "Drug occupies the receptor → natural signal blocked."
**Panel 3 — Partial Agonism:** Draw a sliding dimmer switch (not an on/off switch). Show three positions: Full agonist (100%, bright), Partial agonist (50%, moderate glow), Antagonist (0%, dark). Use ThriveNPs Accent Periwinkle (#7080D0) for the partial agonist zone. Label: "Drug as thermostat — turns signal up when low, down when high."
**Background:** Soft Background (#F8E0F8) for each panel. Text in #181818. Rounded corners on panels. ThriveNPs logo top-right.

### Notes
________________________________________
________________________________________
________________________________________

---

# DIAGRAM 2: SSRIs vs. SNRIs vs. TCAs vs. MAOIs

---

## Markdown/ASCII Diagram

```
ANTIDEPRESSANT MECHANISMS COMPARED
════════════════════════════════════

WHAT EACH CLASS DOES TO MONOAMINES:

                  SEROTONIN (5-HT)    NOREPINEPHRINE (NE)    DOPAMINE (DA)
                  ───────────────     ──────────────────     ─────────────
SSRIs             ████████████████     ░░░░░░░░░░░░░░░░     ░░░░░░░░░░░░
                  ↑ BLOCKS 5-HT       (no direct effect)    (no direct effect)
                    reuptake

SNRIs             ████████████████     ████████████████      ░░░░░░░░░░░░
                  ↑ BLOCKS 5-HT       ↑ BLOCKS NE           (no direct effect)
                    reuptake             reuptake
                  (5-HT first;        (kicks in at
                   all doses)           higher doses for
                                        venlafaxine)

TCAs              ████████████████     ████████████████      ░░░░░░░░░░░░
                  ↑ BLOCKS 5-HT       ↑ BLOCKS NE           (minimal)
                    reuptake             reuptake
                  PLUS hits: H1 (sedation), M1 (dry mouth/constipation),
                  alpha-1 (orthostatic hypotension)
                  → "dirty" drugs = more side effects from off-target hits

MAOIs             ████████████████     ████████████████      ████████████████
                  ↑ ALL THREE go up because the ENZYME that breaks
                    them down (MAO) is blocked
                  MAO-A breaks down: 5-HT, NE, DA
                  MAO-B breaks down: DA (primarily), phenylethylamine
                  → Non-selective = floods ALL monoamines
                  → WHY tyramine reaction: Tyramine (in aged food) normally
                    broken down by gut MAO-A. If gut MAO-A blocked → tyramine
                    absorbed → releases massive NE → hypertensive crisis

VISUALIZING THE "DIRTY" vs. "CLEAN" SPECTRUM:

CLEAN ◄──────────────────────────────────────► DIRTY
  │                                              │
  Escitalopram    Sertraline    Venlafaxine    Amitriptyline
  (hits 1          (hits 1-2    (hits 2        (hits 5+
   target)          targets)     targets)        targets)

  Fewer side                              More side effects,
  effects,                                more drug interactions,
  fewer                                   more danger in
  interactions                            overdose

KEY TAKEAWAY:
┌─────────────────────────────────────────────────────────┐
│  SSRIs   = sniper rifle (1 target: serotonin)           │
│  SNRIs   = rifle with scope (2 targets: 5-HT + NE)     │
│  TCAs    = shotgun (2 main + many off-targets)          │
│  MAOIs   = demolition crew (block the breakdown enzyme  │
│            → everything goes up)                         │
└─────────────────────────────────────────────────────────┘
```

## Designer Blueprint

**Layout:** Vertical column chart with four rows (SSRI, SNRI, TCA, MAOI), three columns (5-HT, NE, DA).
**Each cell:** Colored bar showing relative blockade strength. Filled bars = active blockade. Empty/dotted bars = no effect. Use gradient from light (mild effect) to dark (strong effect).
**Color coding:** 5-HT column in ThriveNPs Primary Pink (#E83088). NE column in ThriveNPs Primary Purple (#6848C8). DA column in ThriveNPs Accent Periwinkle (#7080D0).
**TCA row:** Add small icons for off-target receptors (H1 = pillow/sleep icon, M1 = dry mouth icon, alpha-1 = down-arrow/BP icon) to show why TCAs are "dirty."
**MAOI row:** Show an enzyme (MAO) with a large red X through it, with all three monoamine bars fully lit.
**Bottom:** Spectrum bar from "Clean" (green) to "Dirty" (red) with drug names placed along it.
**Background:** #F8E0F8. Text: #181818.

### Notes
________________________________________
________________________________________
________________________________________

---

# DIAGRAM 3: BUPROPION vs. MIRTAZAPINE vs. TRAZODONE

---

## Markdown/ASCII Diagram

```
WHY THEY FEEL DIFFERENT CLINICALLY
════════════════════════════════════

These three antidepressants avoid the serotonin reuptake mechanism
entirely (or use it differently). That's why they "feel" so different
from SSRIs and from each other.

BUPROPION (Wellbutrin)
──────────────────────
Mechanism: NE + DA reuptake blockade (NO serotonin)

   NE pump: BLOCKED ████    DA pump: BLOCKED ████    5-HT pump: OPEN ░░░░

   Clinical feel:
   ┌─────────────────────────────────────────┐
   │  ↑ Energy, motivation, concentration    │
   │  ↑ Alertness (can cause insomnia)       │
   │  ↔ No sexual dysfunction                │
   │  ↔ Weight-neutral or mild loss          │
   │  ↑ Can worsen anxiety (NE + DA)         │
   │  ⚡ Lowers seizure threshold             │
   └─────────────────────────────────────────┘
   Analogy: "Turns up the energy dial without
             touching the serotonin system"

MIRTAZAPINE (Remeron)
─────────────────────
Mechanism: Alpha-2 autoreceptor ANTAGONIST (releases NE + 5-HT)
         + H1 blockade + 5-HT2A/2C/3 blockade

   Alpha-2 block:  ████  (releases NE + 5-HT from storage)
   H1 block:       ████  (SEDATION + APPETITE ↑↑↑)
   5-HT2C block:   ████  (WEIGHT GAIN + APPETITE ↑↑)
   5-HT2A block:   ████  (deep sleep, less anxiety)
   5-HT3 block:    ████  (anti-nausea)

   Clinical feel:
   ┌─────────────────────────────────────────┐
   │  ↑↑ Sedation (especially at LOW doses)  │
   │  ↑↑ Appetite and weight gain            │
   │  ↓ Nausea (5-HT3 blockade)             │
   │  ↔ Less sexual dysfunction than SSRIs   │
   │  ↑ Deep sleep improvement               │
   └─────────────────────────────────────────┘
   Analogy: "The cozy blanket drug —
             makes you sleep, eat, and calm down"

   ⚡ PARADOX: MORE sedating at 15 mg than 30-45 mg

   15 mg:  H1 blockade DOMINATES → heavy sedation
           ████████████████████████████ = H1
           ████                         = NE release

   30-45 mg: NE activation partially OVERRIDES H1
           ████████████████████████████ = H1
           ████████████████████████     = NE release
           (NE "wakes you up" against the sedation)

TRAZODONE (Desyrel)
───────────────────
Mechanism: 5-HT2A ANTAGONIST (primary at low dose)
         + serotonin reuptake inhibitor (kicks in at HIGH dose)
         + H1 blockade + alpha-1 blockade

   LOW DOSE (25-100 mg — insomnia use):
   5-HT2A block:   ████████████  (promotes deep sleep)
   H1 block:       ████████████  (sedation)
   Alpha-1 block:  ████████      (orthostatic hypotension)
   5-HT reuptake:  ████          (minimal at this dose)

   HIGH DOSE (150-400 mg — antidepressant):
   5-HT2A block:   ████████████  (still present)
   H1 block:       ████████████  (still present)
   Alpha-1 block:  ████████████  (more orthostasis)
   5-HT reuptake:  ████████████  (NOW antidepressant)

   Clinical feel:
   ┌─────────────────────────────────────────┐
   │  ↑↑ Sedation (primary use at low dose)  │
   │  ↓ Blood pressure (orthostatic)         │
   │  ⚠ Priapism risk (alpha-1 blockade)     │
   │  ↔ Less sexual dysfunction than SSRIs   │
   │  ↔ Weight changes minimal               │
   └─────────────────────────────────────────┘
   Analogy: "The nightcap drug — sedation is the
             feature, not the bug (at low dose)"

SIDE-BY-SIDE SUMMARY:
┌──────────────┬───────────┬───────────────┬───────────────┐
│              │ Bupropion │ Mirtazapine   │ Trazodone     │
├──────────────┼───────────┼───────────────┼───────────────┤
│ Energy       │ ↑↑↑       │ ↓↓ (low dose) │ ↓↓            │
│ Sedation     │ ↓         │ ↑↑↑           │ ↑↑↑           │
│ Appetite     │ ↓         │ ↑↑↑           │ ↔             │
│ Weight       │ ↓/↔       │ ↑↑↑           │ ↔             │
│ Sexual SE    │ ↓ (none)  │ ↓ (less)      │ ↓ (less)      │
│ Anxiety      │ ↑ (worse) │ ↓ (better)    │ ↓ (better)    │
│ Sleep        │ ↓ (worse) │ ↑↑↑ (better)  │ ↑↑↑ (better)  │
│ Nausea       │ ↑         │ ↓↓ (anti-naus)│ ↔             │
│ Primary use  │ Depression│ Depression +  │ Insomnia      │
│  in practice │ + energy  │ appetite/sleep│ (low dose)    │
└──────────────┴───────────┴───────────────┴───────────────┘
```

## Designer Blueprint

**Layout:** Three vertical panels side by side, each representing one medication.
**Panel header:** Medication name in a colored banner (Bupropion = energetic yellow-orange; Mirtazapine = deep calming purple #6848C8; Trazodone = sleepy blue-periwinkle #7080D0).
**Inside each panel:** Horizontal bar charts showing receptor actions with intensity levels. Use color saturation to indicate strength (darker = stronger blockade).
**Below panels:** A comparison radar chart with axes for Energy, Sedation, Appetite, Weight, Sexual SE, Anxiety, Sleep. Each medication plotted as a different-colored overlay.
**Special callout box** for mirtazapine paradox: Two-bar comparison (15 mg vs 30-45 mg) with a lightbulb icon and the text "Lower dose = MORE sedation."
**Background:** #F8E0F8. Text: #181818. ThriveNPs logo.

### Notes
________________________________________
________________________________________
________________________________________

---

# DIAGRAM 4: TYPICAL vs. ATYPICAL ANTIPSYCHOTICS (D2 vs. 5-HT2A BALANCE)

---

## Markdown/ASCII Diagram

```
TYPICAL vs. ATYPICAL: THE D2/5-HT2A BALANCE
══════════════════════════════════════════════

THE CORE CONCEPT:
Both types block D2 receptors. The difference is
HOW MUCH and WHAT ELSE they do.

TYPICAL (FIRST-GEN) ANTIPSYCHOTICS:
─────────────────────────────────────
D2 blockade:   ████████████████████████████████  (VERY STRONG)
5-HT2A block:  ████                              (minimal)

   Strong D2 blockade in ALL four dopamine pathways:

   MESOLIMBIC    → ✅ Reduces positive symptoms (hallucinations,
   (reward)           delusions) — THIS IS THE GOAL

   MESOCORTICAL  → ❌ Worsens negative/cognitive symptoms
   (thinking)         (dopamine was already LOW here)

   NIGROSTRIATAL → ❌ Causes EPS: dystonia, akathisia,
   (movement)         parkinsonism, tardive dyskinesia

   TUBEROINFUND. → ❌ Raises prolactin: gynecomastia,
   (hormone)          galactorrhea, menstrual changes

   PROBLEM: D2 blockade is a blunt instrument —
   can't selectively block only the pathway you want.

ATYPICAL (SECOND-GEN) ANTIPSYCHOTICS:
──────────────────────────────────────
D2 blockade:   ████████████████                  (moderate)
5-HT2A block:  ████████████████████████████████  (STRONG)

   5-HT2A blockade MODULATES the D2 blockade:

   In the NIGROSTRIATAL pathway (movement):
   ┌──────────────────────────────────────────────┐
   │  5-HT2A normally INHIBITS dopamine release   │
   │  Blocking 5-HT2A → RELEASES some dopamine    │
   │  → Partially counteracts D2 blockade here     │
   │  → LESS EPS                                   │
   └──────────────────────────────────────────────┘

   In the TUBEROINFUNDIBULAR pathway (prolactin):
   ┌──────────────────────────────────────────────┐
   │  Same principle: 5-HT2A blockade releases    │
   │  some dopamine → counteracts D2 block here   │
   │  → LESS prolactin elevation                   │
   └──────────────────────────────────────────────┘

   In the MESOLIMBIC pathway (psychosis):
   ┌──────────────────────────────────────────────┐
   │  D2 blockade still dominant here             │
   │  5-HT2A effect less impactful in this path   │
   │  → STILL controls positive symptoms           │
   └──────────────────────────────────────────────┘

VISUAL COMPARISON:

   TYPICAL FGA               ATYPICAL SGA
   ┌──────────────┐         ┌──────────────┐
   │   D2 █████   │         │   D2 ████    │
   │              │         │   5-HT2A ████│
   ├──────────────┤         ├──────────────┤
   │  Psychosis ✅│         │  Psychosis ✅│
   │  EPS     ↑↑↑│         │  EPS     ↑   │
   │  Prolact ↑↑↑│         │  Prolact ↑   │
   │  Metabol ↑  │         │  Metabol ↑↑↑ │
   │  Sedation ↑ │ (high-  │  Sedation ↑↑ │
   │             │  potency)│             │
   └──────────────┘         └──────────────┘

   TRADE-OFF: Atypicals traded EPS/prolactin
              risk for METABOLIC risk
              (weight, diabetes, lipids)

SPECIAL CASES:

   ARIPIPRAZOLE (Partial Agonist):
   ┌──────────────────────────────────────────┐
   │  D2: PARTIAL agonist (not full blocker)  │
   │  Acts as thermostat, not off-switch      │
   │  → Lowest metabolic risk                 │
   │  → Lowest prolactin (may even decrease)  │
   │  → BUT: akathisia is the trade-off       │
   └──────────────────────────────────────────┘

   CLOZAPINE (Unique Profile):
   ┌──────────────────────────────────────────┐
   │  D2: LOOSE binding (fast off-rate)       │
   │  5-HT2A: Strong                          │
   │  D4: Strong                              │
   │  M1, H1, alpha-1: All blocked            │
   │  → Why it works when nothing else does   │
   │  → Why it has so many side effects       │
   │  → Gold standard for treatment resistance│
   └──────────────────────────────────────────┘
```

## Designer Blueprint

**Layout:** Split-screen. Left half = Typical FGA brain diagram. Right half = Atypical SGA brain diagram.
**Brain diagrams:** Simplified brain outline with four dopamine pathways highlighted and labeled (mesolimbic, mesocortical, nigrostriatal, tuberoinfundibular). Color-code each pathway.
**FGA side:** Heavy red blockade symbols (X) on ALL four pathways. D2 blockade bar = large and dominant. Small 5-HT2A bar.
**SGA side:** Moderate blockade on mesolimbic (effective). Lighter/partial blockade on other three pathways (5-HT2A releasing some dopamine). Both D2 and 5-HT2A bars shown, more balanced.
**Center divider:** A balance scale icon. FGA side weighted toward "EPS + Prolactin." SGA side weighted toward "Metabolic Risk."
**Bottom:** Special callout boxes for Aripiprazole (thermostat icon) and Clozapine (gold star icon).
**Colors:** Use ThriveNPs Primary Pink (#E83088) for D2 blockade. Use ThriveNPs Primary Purple (#6848C8) for 5-HT2A blockade. Background: #F8E0F8.

### Notes
________________________________________
________________________________________
________________________________________

---

# DIAGRAM 5: WHY DELAYED ONSET HAPPENS

---

## Markdown/ASCII Diagram

```
WHY DON'T ANTIDEPRESSANTS WORK IMMEDIATELY?
════════════════════════════════════════════

The reuptake pump is blocked within HOURS.
But clinical improvement takes WEEKS.
Here's why:

DAY 1: Drug blocks serotonin reuptake pump
────────────────────────────────────────────
   Synapse floods with serotonin:
   ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○

   BUT the presynaptic neuron notices → activates
   5-HT1A AUTORECEPTORS (the "thermostat"):

   ┌──────────────────────────────────────┐
   │  Autoreceptor says:                  │
   │  "Too much serotonin detected!       │
   │   SLOW DOWN production + release!"   │
   │                                      │
   │  5-HT1A autoreceptor: ████ ACTIVE    │
   │  Serotonin firing rate: ↓↓↓ REDUCED  │
   └──────────────────────────────────────┘

   NET RESULT: Extra serotonin from pump blockade
   is CANCELLED OUT by reduced firing.
   → Patient doesn't feel better yet.
   → May feel WORSE (side effects without benefit).

WEEKS 1-3: Autoreceptors start to DESENSITIZE
──────────────────────────────────────────────
   Continuous flooding → autoreceptors "give up":

   ┌──────────────────────────────────────┐
   │  Autoreceptor says:                  │
   │  "Fine, this high level is the       │
   │   new normal. Stop fighting it."     │
   │                                      │
   │  5-HT1A autoreceptor: ██ weakening   │
   │  Serotonin firing rate: ↑ recovering │
   └──────────────────────────────────────┘

   NET RESULT: Serotonin starts to actually
   INCREASE in the synapse (pump blocked AND
   firing rate recovering).
   → Some patients notice early improvement.

WEEKS 4-8: DOWNSTREAM ADAPTIVE CHANGES
──────────────────────────────────────────
   The REAL therapeutic magic:

   ┌──────────────────────────────────────┐
   │  With sustained serotonin increase:  │
   │                                      │
   │  1. Postsynaptic receptors adjust    │
   │     (downregulate/sensitize)         │
   │                                      │
   │  2. Gene expression changes          │
   │     (BDNF ↑ = brain growth factor)   │
   │                                      │
   │  3. Neuroplasticity increases        │
   │     (new connections form)           │
   │                                      │
   │  4. Neural circuits remodel          │
   │     (mood networks strengthen)       │
   └──────────────────────────────────────┘

   → This is why full response takes 6-8 weeks.
   → And why you should wait adequate trial
     before concluding "this med doesn't work."

TIMELINE VISUALIZATION:

Day 1          Week 2          Week 4          Week 8
  │               │               │               │
  │ Pump blocked  │ Autoreceptors │ Downstream    │ Full
  │ Side effects  │ desensitizing │ changes       │ therapeutic
  │ appear        │ Some relief   │ Building      │ response
  │ No benefit    │ begins        │               │
  ▼               ▼               ▼               ▼
  ░░░░░░░░░░░░░░░▓▓▓▓▓▓▓▓▓▓▓▓▓▓████████████████████
  Side effects ←─────────────→ Benefits accumulate
  (front-loaded)                (back-loaded)

💬 PATIENT COUNSELING SCRIPT:
"The medication is working in your brain from day one,
but your brain needs time to adjust. Think of it like
physical therapy — the exercises start right away, but
you don't feel stronger for weeks. Most people start
noticing a difference around weeks 2-4, with full
benefit by weeks 6-8."
```

## Designer Blueprint

**Layout:** Vertical timeline infographic flowing top to bottom.
**Three phases:** Day 1 (top), Weeks 1-3 (middle), Weeks 4-8 (bottom). Each phase is a horizontal band.
**Phase 1 (Day 1):** Show synapse with blocked pump (green checkmark on pump). But autoreceptor is active (red warning icon). Arrows showing "serotonin up" and "firing down" canceling each other. Color: muted/gray.
**Phase 2 (Weeks 1-3):** Autoreceptor fading (ghosted out). Serotonin actually rising. Color: transitioning from gray to light pink (#F8E0F8).
**Phase 3 (Weeks 4-8):** Downstream changes shown as branching neural connections (like a tree growing). BDNF label. Neuroplasticity arrows. Color: full ThriveNPs Primary Pink (#E83088).
**Side bar:** A gradient thermometer showing side effects starting high and decreasing, while benefits start low and increase. Cross-over point at ~week 2-3.
**Background:** White (#FFFFFF) with section breaks in #F8E0F8. Text: #181818.

### Notes
________________________________________
________________________________________
________________________________________

---

# DIAGRAM 6: WHY COMMON SIDE EFFECTS HAPPEN

---

## Markdown/ASCII Diagram

```
CONNECTING RECEPTOR ACTIONS TO SIDE EFFECTS
═════════════════════════════════════════════

SEXUAL DYSFUNCTION (SSRIs, SNRIs)
─────────────────────────────────
   ↑ Serotonin in SPINAL CORD pathways:
   ┌──────────────────────────────────────┐
   │  5-HT2A/2C activation in spinal     │
   │  cord → INHIBITS dopamine release    │
   │  in reward/pleasure pathways         │
   │                                      │
   │  5-HT2A → ↓ arousal                 │
   │  5-HT2C → ↓ orgasm, ↓ libido        │
   │  ↓ DA in reward → ↓ desire           │
   │  ↑ 5-HT in spinal cord → ↓ ejac.    │
   │                                      │
   │  WHY bupropion doesn't cause this:   │
   │  No serotonin activity = no spinal   │
   │  5-HT2 activation = no sexual SE     │
   └──────────────────────────────────────┘

WEIGHT GAIN (Olanzapine, Mirtazapine, Paroxetine)
──────────────────────────────────────────────────
   Multiple receptor pathways converge:
   ┌──────────────────────────────────────┐
   │  H1 blockade → ↑ appetite            │
   │  (histamine normally suppresses      │
   │   appetite in hypothalamus)          │
   │                                      │
   │  5-HT2C blockade → ↑ appetite       │
   │  (5-HT2C normally signals satiety)   │
   │                                      │
   │  Metabolic disruption → insulin      │
   │  resistance (especially olanzapine,  │
   │  clozapine — mechanism not fully     │
   │  understood but may involve direct   │
   │  pancreatic effects)                 │
   │                                      │
   │  MORE H1 + 5-HT2C block             │
   │  = MORE weight gain                  │
   │  (Olanzapine hits BOTH hard)         │
   └──────────────────────────────────────┘

SEDATION (Quetiapine, Mirtazapine, TCAs, Trazodone)
────────────────────────────────────────────────────
   ┌──────────────────────────────────────┐
   │  H1 blockade → drowsiness           │
   │  (same mechanism as Benadryl)        │
   │                                      │
   │  Alpha-1 blockade → fatigue,         │
   │  orthostatic hypotension             │
   │                                      │
   │  M1 blockade → cognitive slowing     │
   │                                      │
   │  5-HT2A blockade → promotes          │
   │  slow-wave sleep (deeper sleep)      │
   │                                      │
   │  MOST sedating = H1 + alpha-1 + M1  │
   │  (TCAs, olanzapine, clozapine)       │
   └──────────────────────────────────────┘

ACTIVATION / ANXIETY (SSRIs early, Bupropion)
─────────────────────────────────────────────
   ┌──────────────────────────────────────┐
   │  SSRIs (early treatment):            │
   │  Sudden ↑ serotonin activates        │
   │  5-HT2C and 5-HT3 receptors →       │
   │  anxiety, restlessness, insomnia,    │
   │  GI upset                            │
   │  (This usually fades in 1-2 weeks    │
   │   as receptors adapt)                │
   │                                      │
   │  Bupropion:                          │
   │  ↑ NE + DA → sympathetic activation  │
   │  → anxiety, insomnia, agitation      │
   │  (dose-related; worse in anxious pts)│
   │                                      │
   │  WHY "start low, go slow" in         │
   │  anxious patients:                   │
   │  Lower starting dose = less initial  │
   │  serotonin/NE surge = less activation│
   └──────────────────────────────────────┘

RECEPTOR-TO-SIDE-EFFECT MASTER KEY:
┌──────────────────┬──────────────────────────────────┐
│ RECEPTOR BLOCKED │ SIDE EFFECTS                     │
├──────────────────┼──────────────────────────────────┤
│ H1 (histamine)   │ Sedation, weight gain, appetite↑ │
│ M1 (muscarinic)  │ Dry mouth, constipation, blurred │
│                  │ vision, urinary retention,        │
│                  │ cognitive slowing, tachycardia    │
│ Alpha-1          │ Orthostatic hypotension,          │
│ (adrenergic)     │ dizziness, sedation, priapism     │
│ D2 (dopamine)    │ EPS, akathisia, prolactin ↑,     │
│                  │ anhedonia, cognitive dulling       │
│ 5-HT2A           │ When ACTIVATED: anxiety,          │
│ (serotonin)      │ insomnia. When BLOCKED: sedation, │
│                  │ deep sleep, less sexual SE         │
│ 5-HT2C           │ When BLOCKED: weight gain,        │
│ (serotonin)      │ appetite ↑, less sexual SE        │
│ 5-HT3            │ When ACTIVATED: nausea, GI upset  │
│ (serotonin)      │ When BLOCKED: anti-nausea         │
└──────────────────┴──────────────────────────────────┘
```

## Designer Blueprint

**Layout:** Four quadrant poster. Top-left = Sexual Dysfunction. Top-right = Weight Gain. Bottom-left = Sedation. Bottom-right = Activation/Anxiety.
**Each quadrant:** Central receptor icon (styled as a lock/key) with arrows pointing to side effect symptoms (illustrated as patient-facing icons: broken heart for sexual dysfunction, scale for weight, moon/ZZZ for sedation, lightning bolt for activation).
**Color coding by receptor:** H1 = warm orange. M1 = teal. Alpha-1 = dark purple (#6848C8). D2 = blue (#7080D0). 5-HT subtypes = pink variations (#E83088 for 2A, lighter for 2C, lightest for 3).
**Master key table** at the bottom: Clean two-column table with receptor symbols in color, matching the quadrant icons.
**Background:** #F8E0F8 per quadrant with white dividers. Text: #181818.

### Notes
________________________________________
________________________________________
________________________________________

---

# MECHANISM-TO-SYMPTOM MAPPING PAGE

---

## What Each Receptor Action Tends to Cause

| Receptor Action | Clinical Consequences (When Drug Activates or Increases NT at This Receptor) | Clinical Consequences (When Drug Blocks This Receptor) |
|---|---|---|
| **5-HT1A** (serotonin) | ↓ Anxiety, ↓ depression (therapeutic); autoreceptor: ↓ serotonin release (initially counterproductive) | Rarely blocked therapeutically |
| **5-HT2A** (serotonin) | Anxiety, insomnia, psychosis (hallucinations in the case of psychedelics) | ↑ Sleep quality, ↓ anxiety, ↓ EPS (in nigrostriatal pathway), ↓ sexual dysfunction |
| **5-HT2C** (serotonin) | ↓ Appetite, ↓ weight (therapeutic in lorcaserin, now withdrawn); anxiety | ↑ Appetite, ↑ weight gain; may ↓ sexual dysfunction |
| **5-HT3** (serotonin) | Nausea, vomiting, diarrhea, GI cramping | Anti-nausea (ondansetron mechanism); ↓ GI side effects |
| **D2** (dopamine) | Psychosis if excessive (mesolimbic); reward, motivation, pleasure if normal | ↓ Psychosis (mesolimbic = therapeutic); EPS (nigrostriatal); ↑ prolactin (tuberoinfundibular); cognitive/motivational blunting (mesocortical) |
| **D3** (dopamine) | Reward processing, cognition | May improve negative/cognitive symptoms (cariprazine's target) |
| **NE reuptake transporter** | When blocked: ↑ energy, ↑ alertness, ↑ concentration, ↑ BP/HR; ↓ pain perception | N/A (blockade = increased NE) |
| **5-HT reuptake transporter** | When blocked: ↑ serotonin → eventual ↓ depression, ↓ anxiety; early ↑ anxiety/GI/sexual SE | N/A (blockade = increased 5-HT) |
| **DA reuptake transporter** | When blocked: ↑ motivation, ↑ energy, ↑ concentration, ↑ reward; risk of abuse at high blockade | N/A (blockade = increased DA) |
| **H1** (histamine) | Wakefulness, ↓ appetite (endogenous histamine function) | Sedation, drowsiness, weight gain, ↑ appetite, cognitive slowing |
| **M1** (muscarinic/cholinergic) | Memory, GI motility, salivation, bladder contraction (endogenous ACh function) | Dry mouth, constipation, blurred vision, urinary retention, tachycardia, cognitive impairment, delirium (elderly) |
| **Alpha-1** (adrenergic) | Vasoconstriction, alertness (endogenous NE function) | Orthostatic hypotension, dizziness, reflex tachycardia, sedation, nasal congestion, priapism (rare) |
| **Alpha-2 autoreceptor** | When activated: ↓ NE + 5-HT release (acts as a "brake") | When blocked: ↑ NE + 5-HT release (mirtazapine's main mechanism — "releases the brake") |

> ✅ **Clinical Pearl:** When a patient develops a new side effect, trace it back to the receptor. If you know what receptors their medication hits, you can usually predict and explain the side effect. This is the heart of clinical psychopharmacology.

### Notes
________________________________________
________________________________________
________________________________________

---

# 10 MECHANISM MEMORY ANCHORS

*Analogy-based, clinically accurate memory aids.*

---

**1. SSRIs = "Dam on a River"**
The serotonin reuptake pump is like a drainage pipe at the bottom of a river. SSRIs plug that drain → water (serotonin) levels rise in the river (synapse). The river doesn't flood instantly — it takes time for the water level to reach a new equilibrium. That's why onset takes weeks.

**2. MAOIs = "Fired the Cleanup Crew"**
MAO enzymes are the janitors that sweep up monoamines after they're released. MAOIs fire the janitors → serotonin, norepinephrine, and dopamine pile up everywhere. Great for mood, but now tyramine (another substance the janitors clean up) also piles up from food → dangerous blood pressure spikes.

**3. Bupropion = "The Espresso of Antidepressants"**
It boosts norepinephrine and dopamine — the same neurotransmitters that caffeine indirectly increases. No serotonin activity = no sexual side effects, no serotonin syndrome risk. But just like too much coffee, it can cause anxiety, insomnia, and (rarely) seizures.

**4. Mirtazapine = "Releasing the Emergency Brake"**
Alpha-2 autoreceptors are the parking brake on NE and 5-HT release. Mirtazapine blocks that brake → the neurons release more of both. Meanwhile, H1 blockade is like a weighted blanket on top — at low doses, the blanket wins (sedation). At higher doses, the released NE starts pushing through.

**5. Typical Antipsychotics = "Sledgehammer on D2"**
They hit the D2 receptor hard everywhere in the brain — like using a sledgehammer to hang a picture. The picture gets hung (psychosis treated), but you also crack the wall (EPS), break the frame next to it (prolactin), and wake up the neighbors (extrapyramidal symptoms).

**6. Atypical Antipsychotics = "Sledgehammer + Pillow"**
Same D2 blockade, but 5-HT2A blockade acts like a pillow on the nigrostriatal and tuberoinfundibular pathways — cushions the blow. Less EPS, less prolactin. But the pillow adds weight (metabolic side effects).

**7. Aripiprazole = "The Thermostat"**
A partial D2 agonist doesn't turn dopamine fully on or fully off — it sets a temperature. If the room is too hot (too much DA = psychosis), it cools things down. If too cold (too little DA = negative symptoms), it warms things up. Downside: the thermostat can be a bit jittery (akathisia).

**8. Clozapine = "The Last Resort Specialist"**
Clozapine binds loosely to D2 (like a guest who doesn't overstay their welcome) but hits dozens of other receptors. Think of it as a specialist who works differently than everyone else — more effective for the hardest cases, but requires constant supervision (blood draws, monitoring).

**9. Lithium = "The Ion That Calms the Storm"**
Lithium is a simple ion (like sodium or potassium) that enters neurons and stabilizes multiple intracellular signaling cascades. It's like adding a stabilizer to a ship in rough seas — the ship still moves, but the wild swings dampen. The narrow therapeutic window means too little stabilizer = still rocking, too much = the ship tips over (toxicity).

**10. Lamotrigine = "The Slow Builder"**
Lamotrigine stabilizes neuronal membranes by blocking sodium channels — like gradually reinforcing a levee. You have to build it slowly (titrate over weeks) because rushing construction can cause a catastrophic failure (SJS/TEN rash). Once built, it's the best protection against the depressive floods of bipolar disorder.

### Notes
________________________________________
________________________________________
________________________________________

---

*ThriveNPs — Psychopharmacology Mastery*
*Simplified Mechanism Diagrams — End of Document*
