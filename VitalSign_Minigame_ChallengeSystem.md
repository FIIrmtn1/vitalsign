# Vital Sign — Minigame & Adaptive Challenge System

---

## 1. Minigame: "Microscope Lab" (กล้องจุลทรรศน์)

### 1.1 Overview

A precision microscopy minigame where the player examines real-time simulated blood/tissue samples. This replaces the traditional "click a button → get lab results" flow with an active hands-on diagnostic step.

### 1.2 When It Appears

After the player orders a lab test (CBC, PBS, serology, etc.), instead of instant results, the player enters the **Lab View** — a first-person microscope interface. They must find, focus, and identify the diagnostic clues themselves.

**Exception**: Routine tests (e.g., CBC numerical values) still appear as auto-generated reports. The microscope minigame is reserved for:
- Peripheral Blood Smear (PBS) — IDA, Dengue, SLE
- Malaria / Parasite smear
- NS1 antigen interpretation
- Any "visual diagnosis" step

### 1.3 Mechanics

| Element | Behavior |
|---|---|
| **Stage** | Glass slide appears. Player can drag to move the field of view (X/Y). |
| **Focus Wheel** | Scroll to adjust focus. Out-of-focus = blurry blob. Perfect focus = cells are sharp. |
| **Magnification** | 3 levels: 10x (overview), 40x (detailed), 100x (oil immersion, cellular detail). |
| **Markers** | Player can click to tag structures. Correct tags → points. Wrong tags → no penalty, but wastes time. |
| **Timer** | A subtle in-game timer ticks. No hard countdown, but taking too long eats into the diagnosis window. |

### 1.4 Sample Types & What to Find

| Disease | Slide | What Player Must Identify |
|---|---|---|
| **IDA** | PBS | Hypochromic microcytic RBCs, pencil cells, anisocytosis |
| **Dengue** | PBS | Reactive lymphocytes (atypical lymphs), low platelets |
| **SLE** | PBS (ANA is separate) | Leukopenia, thrombocytopenia — plus a "bonus" if they spot LE cells (rare, extra points) |
| **Influenza** | Rapid test strip | Interpret a simulated RIDT — one line (negative) vs two lines (positive) |
| **Healthy** | Normal PBS | Biconcave RBCs, normal WBC differential — confirm "no abnormality" |

**Progression**: Early cases show clean slides with obvious findings. Later cases add distractors — artifacts, overlapping cells, borderline morphologies.

### 1.5 Skill Integration

| Skill Unlock | Effect in Microscope |
|---|---|
| **Nursing Gaze** | A subtle glow on the most abnormal cell |
| **Detail Sight** | Glow on 2 findings + one "edge of frame" clue (slide is positioned so player must move to find it) |
| **Pattern Sense** | After finding 2 clues, a dotted line connects related cells (e.g., pencil cell → hypochromic cell) |

### 1.6 UI Mockup (Text Description)

```
┌──────────────────────────────────────────────┐
│  🔬 ห้องปฏิบัติการ  —  PBS: คุณรุ้ง (Day 4)    │
│  ┌────────────────────────────────────┐       │
│  │                                    │       │
│  │    [ magnified cell view —         │       │
│  │      draggable, focusable ]        │       │
│  │                                    │       │
│  │    ● ← tagged "Hypochromic RBC"   │       │
│  │                                    │       │
│  └────────────────────────────────────┘       │
│  🔍 [10x] [40x] [100x]    ⚙️ Focus: ═══●═══    │
│  📋 Findings collected: 2/4 required           │
│  ⏱️ Time elapsed: 0:45                        │
│  [✅ Confirm Slide]                            │
└──────────────────────────────────────────────┘
```

---

## 2. Challenging System: "The Shifting Diagnosis" (No Fixed Solution)

### 2.1 Core Philosophy

> Every patient is a unique puzzle. There is no script. The game does not know the "correct" answer until the player commits — and sometimes, there *isn't* one correct answer.

This system ensures **zero two playthroughs are the same**. The player cannot memorize solutions. They must *think* every time.

### 2.2 Three Layers of Variability

#### Layer 1: Symptom Morphing (Presentation Variability)

Each disease has a **symptom pool**. The game procedurally selects which symptoms appear and at what severity. Critically, symptoms from *different* diseases can overlap.

**Example — IDA (Iron Deficiency Anemia)**:

| Symptom | Pool Type | Always Shown? | Notes |
|---|---|---|---|
| Fatigue | Major | Yes | Always present |
| Pale conjunctiva | Major | 90% chance | Highly reliable |
| Glossitis | Minor | 60% chance | Can be absent |
| Koilonychia (spoon nail) | Minor | 40% chance | Classic but not always present |
| Pica (ice chewing) | Minor | 30% chance | Easy to miss |
| Dyspnea on exertion | Minor | 70% chance | Can overlap with heart/lung disease |
| Tachycardia | Shared | 50% chance | Also seen in dengue, fever, anxiety |

Because symptoms are drawn from a pool, **a patient with IDA might have fatigue + dyspnea + tachycardia but NOT pale conjunctiva or glossitis**. The player must use lab tests to confirm, not rely on visual certainty.

#### Layer 2: The "Red Herring" System (Misleading Data)

Some lab results are deliberately ambiguous. A patient with **early dengue** might have:
- Normal platelets (come later)
- Mildly elevated WBC (contradicts leukopenia)
- Positive tourniquet test (ambiguous — can be positive in other conditions)

The player must decide: *Do I trust the borderline result, or do I wait and re-test?* Re-testing costs time.

**Misleading data types**:

| Type | Example | How It Misleads |
|---|---|---|
| **Borderline value** | Hct 39% (normal is 36-46%) — but patient's baseline is 42% | The rise is masked by still being "in range" |
| **Co-infection** | Flu patient also has mild anemia (unrelated) | Player chases the wrong disease |
| **Patient misinformation** | Patient says "I took paracetamol" but actually took ibuprofen (NSAIDs) | Affects treatment choice; player must catch the inconsistency |
| **Lab error (rare)** | Platelet count reads 80K but actual is 150K (equipment malfunction) | Only appears on Day 5+; player must repeat test to confirm |

#### Layer 3: Dynamic Differential Weighting (The "No Fix" Core)

The game tracks **which diseases the player is good at diagnosing** (accuracy rate per disease across all sessions). When the player starts a new game or a new day, the system:

1. Identifies the player's strongest disease (highest accuracy)
2. Generates a patient whose symptoms **mimic that disease but are actually something else**

**Example**:
- Player is 100% accurate on IDA (always catches it)
- The system generates a patient with: fatigue, pallor, mild dyspnea, low-normal MCV (78 fL)
- **Looks like IDA** — but the actual diagnosis is **Anemia of Chronic Disease** (ACD), not IDA
- The ferritin (which is elevated in ACD, low in IDA) is the deciding factor
- Player must order the right confirmatory test, not assume

The player is being challenged on their *confidence bias*. The game literally attacks your strengths.

**WARNING overlays**: If the player is about to commit to a wrong diagnosis that looks too easy, a subtle internal monologue triggers: *"Wait. This is exactly what I'd expect. Am I seeing what I want to see?"*

---

### 2.3 The Trust-Feedback Loop (Replaces Traditional Difficulty Sliders)

There is no "Easy / Medium / Hard" menu. Difficulty is **emergent** — it comes from the relationship between the player and the patient.

| Trust Level | Patient Behavior | Difficulty Impact |
|---|---|---|
| **High** (≥80%) | Patient volunteers extra symptoms, answers questions fully, follows treatment | EASIER — more data, less ambiguity |
| **Medium** (50-79%) | Patient answers questions but offers nothing extra | STANDARD — baseline game |
| **Low** (<50%) | Patient is guarded, gives short answers, may lie or forget symptoms | HARDER — missing data, false leads |

**How trust is earned/lost**:

| Player Action | Trust Change |
|---|---|
| Listen to full story without interrupting | +5 |
| Explain diagnosis in simple terms | +4 |
| Remember something patient said earlier | +3 |
| Correct diagnosis + timely treatment | +10 |
| Interrupt patient | -5 |
| Order unnecessary/redundant tests | -3 |
| Wrong diagnosis | -15 (major hit) |
| Dismiss patient's concern | -10 |

**Result**: A player who is clinically perfect but cold will face harder cases because patients don't trust them. A warm but slower player gets more help from cooperative patients. Both paths are viable — but different.

---

### 2.4 The Outbreak Mutation System (Endgame Twist)

On Days 5-7, a secondary mechanic activates: **the outbreak mutates**.

A random disease in the current rotation gains a **variant presentation** for that day only:

| Base Disease | Variant | What Changes |
|---|---|---|
| Dengue | **Dengue with GI predominance** | No rash, no retro-orbital pain. Instead: severe vomiting, diarrhea, abdominal pain. Looks like gastroenteritis. |
| Influenza | **Influenza without fever** | Afebrile. Only myalgia, cough, fatigue. Looks like a regular cold. |
| IDA | **IDA with normal MCV** | MCV = 82 fL (borderline). Ferritin is still low, but the classic microcytic clue is hidden. |
| SLE | **SLE with renal-only presentation** | No rash, no arthritis. Only proteinuria + hypertension + mild edema. Looks like primary kidney disease. |

The player does not know which disease (if any) has mutated. They only discover it when the expected pattern doesn't match.

**Purpose**: Prevents rote diagnosis. Even if you know the textbook perfectly, the game tests whether you can handle the *atypical*.

---

### 2.5 Putting It All Together — A Sample Session

```
Day 4. Patient #2: "คุณสมศรี" (name randomized each game)

1. SYMPTOM GENERATION:
   - Disease: IDA (target)
   - Symptoms drawn: Fatigue (major ✓), pale conjunctiva (major ✓), 
     dyspnea (minor ✓), tachycardia (shared ✓), 
     glossitis (minor ✗ — not drawn), koilonychia (minor ✗)
   - Red herring: Patient mentions "palpitations" — could be anxiety, 
     hyperthyroidism, or just the tachycardia from anemia
   - Mistrust trigger: Patient is irritable (low trust start)

2. PLAYER APPROACH:
   - Player takes history: gets fatigue + dyspnea + palpitations
   - Player orders CBC: Hb 9.2, Hct 28%, MCV 92 fL (NORMAL — not microcytic!)
   - Wait — MCV is normal? This shouldn't be IDA...
   - BUT: it's Day 5+ and the mutation system is active
   - The disease mutated: IDA with normal MCV (ferritin is the key)

3. THE TRAP:
   - Player sees normal MCV and thinks "not IDA" 
   - They consider SLE (fatigue + ?) or maybe early dengue 
   - The ferritin test would confirm it, but it's an extra step
   
4. THE RESOLUTION:
   - Player who listens carefully: patient mentions "I've been craving ice" (pica)
   - Player who reads carefully: sees low ferritin in the optional panel
   - Player who rushes: misses it, treats for wrong disease → trust plummets
```

**No two sessions play out the same way.**

---

## 3. Summary: How the Systems Interlock

```
                ┌─────────────────────────┐
                │   PATIENT ENCOUNTER     │
                └──────────┬──────────────┘
                           │
            ┌──────────────┴──────────────┐
            │                             │
            ▼                             ▼
   ┌──────────────────┐        ┌──────────────────┐
   │  HISTORY + EXAM  │        │  LAB INVESTIGATE  │
   │  (dialogue tree) │        │  (microscope lab) │
   └────────┬─────────┘        └────────┬─────────┘
            │                           │
            └──────────┬───────────────┘
                       │
                       ▼
            ┌──────────────────┐
            │  THE SHIFTING    │
            │  DIAGNOSIS       │
            │  (adaptive layer)│
            │  - symptom pool  │
            │  - red herrings  │
            │  - mutation      │
            │  - trust filter  │
            └────────┬─────────┘
                     │
                     ▼
            ┌──────────────────┐
            │  COMMIT TO       │
            │  DIAGNOSIS       │
            └──────────────────┘
                     │
            ┌────────┴────────┐
            ▼                 ▼
    CORRECT ✓           WRONG ✗
    skill unlock ↑      trust ↓
    trust ↑             difficulty ↑
                         (next case adapts)
```

**Core Loop Takeaway**:
- The **Microscope Minigame** replaces passive lab reading with active discovery
- The **Shifting Diagnosis system** ensures no two cases are identical
- The **Trust Loop** replaces traditional difficulty settings with an emergent, relationship-driven challenge
- The **Mutation system** prevents pattern-memorization in late game
