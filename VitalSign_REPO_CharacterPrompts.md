# VitalSign — REPO-Style Character Prompt Designs

> Visual language: R.E.P.O game-inspired robotic puppet aesthetic  
> Low-poly | PS1 vibe | Big expressive eyes | Ball-joint limbs | No mouth | Worn textures | Cute-unsettling balance

---

## 0. REPO Design Language — Core Rules for VitalSign

| Rule | Description |
|---|---|
| **Silhouette** | Simple geometric primitives (sphere head, cylinder torso, block limbs) |
| **Face** | Eyes only — no mouth, no nose. All emotion via eye shape + pupil size |
| **Joints** | Visible ball joints (metal spheres connecting limbs to torso) |
| **Texture** | Worn medical-grade plastic / slightly scuffed metal |
| **Colors** | Desaturated medical palette + one accent color per character |
| **Scale** | Big head (~40% of total height), stubby limbs, long torso |
| **Antenna/lamp** | Each character has a small medical head-lamp (like a doctor's penlight) |
| **Idle wobble** | Slight float/bob animation — puppet-like instability |

---

## 1. Dr. Anawin "Win" Phattharawong (Player Character)

### 1.1 Base Prompt

```
Low-poly 3D character, REPO game art style, robotic puppet doctor.
Soft white plastic body with pale blue accent panels.
Large spherical head (40% of body), two huge glossy black eyes with
small white pupils — slightly downturned for tired expression.
No mouth, no nose.
Cylindrical torso with visible ball-joint shoulders.
Stubby arms ending in rounded mitts (no individual fingers).
Short legs with knee ball joints, slightly bowed stance.
Small silver penlight attached to right temple.
Worn white coat texture — scuffed elbows, minor cracks.
Left arm has a red armband with a white cross (medical).
Antenna on head: short silver rod with blinking blue tip.
Overall height ~4 heads tall.
Slight idle wobble animation.
--ar 3:4 --style raw
```

### 1.2 Expression Variations

| Emotion | Eye Change | Body Change |
|---|---|---|
| **Neutral/Focused** | Medium pupils, steady gaze | Upright posture, arms at sides |
| **Tired/Overworked** | Half-closed eyelids, droopy pupils | Slumped shoulders, head tilted down |
| **Worried** | Wide eyes, tiny pupils, slight vibration | Hands raised to chest height, fidgeting |
| **Confident** | Full open, medium pupils, slight glow | Chest forward, arms behind back (professorial) |
| **Alarmed** | Maximum wide, pupils contracted to dots | Arms flailing, leaning backward |
| **Compassionate** | Soft crescent-shaped eyes (squinted warmly) | Head tilted 15deg, one hand extended forward |

### 1.3 Color Variants

```
Default: White body + blue accents + red armband
Scrubs variant: Light teal body instead of white (post-Day 3 unlock)
Final variant: White + gold trim on armband (post-Day 7, best ending)
Damaged variant: Body cracks visible, one eye flickering (low-health state)
```

### 1.4 Diagnosis-Specific Animations

```
Using stethoscope: Arm extends, circle-disc appears on patient chest
Reading chart: Tablet materializes in hand, eyes scan left-right
Thinking: Index finger taps chin area (even with no mouth), eyes look up-right
Writing prescription: Arm scribbles in air, small paper icon spawns
```

---

## 2. Dr. Preecha (The Mentor)

### 2.1 Base Prompt

```
Low-poly 3D character, REPO game art style, robotic puppet senior doctor.
Aged ivory plastic body with dark teal accent panels — surface has
fine hairline cracks showing years of use.
Large spherical head, two oversized eyes with heavy upper eyelids
(permanently half-lidded — gives stern, knowing look).
Pupils are small dark dots, iris is faded amber.
No mouth, no nose. Deep crease lines in plastic above eyes (permanent frown).
Tall cylindrical torso — longer than Win's (authority presence).
Shoulder ball joints larger than normal (broad-shouldered silhouette).
Full-length white coat with gold-trimmed collar.
Gold nameplate on left chest: "DR. PREECHA" engraved.
Penlight on left temple is gold instead of silver.
Arms often clasped behind back (default stance).
Antenna: short, bent at 45deg angle (old damage).
Legs long, stands perfectly still — no wobble (control).
--ar 3:4 --style raw
```

### 2.2 Expression Variations

| Emotion | Eye Change | Body Change |
|---|---|---|
| **Observing** | Half-lidded, pupils fixed on target | Arms behind back, perfectly still |
| **Disapproving** | Lids lower 75%, faint red glow in pupil | Head tilt 5deg, one eyebrow ridge raised |
| **Approving** | Lids raise to 50%, pupils warm slightly | Nodding — whole torso bobs once |
| **Angry** | Eyes full open (shocking), red glow | Arms drop to sides, leaning forward |
| **Proud** | Lids at 25%, pupils normal | Hand extends toward Win (pat on head gesture) |

---

## 3. Nurse Mali (The Anchor)

### 3.1 Base Prompt

```
Low-poly 3D character, REPO game art style, robotic puppet head nurse.
Warm cream plastic body with forest green accent panels.
Head is spherical but slightly wider than Win's — gives approachable look.
Eyes are large, almond-shaped with a slight upward tilt at outer corners.
Pupils are warm brown, medium size, with a soft white catchlight.
No mouth — but the cheek plastic is molded into a gentle curve
(permanent half-smile illusion).
Sturdy cylindrical torso, slightly shorter and wider than Win's (grounded).
Nurse's cap on head: crisp white trapezoid with a small green cross.
Ball joints are slightly looser — movements are fluid, not rigid.
Penlight clipped to collar, not temple.
Antenna: short with a warm orange glow (like a candle).
Arms always slightly bent, hands visible and open (ready to help).
Green wristband on left arm with "MALI" in white text.
Apron-like plastic overlay on torso with three pockets containing
tiny colored pill-bottle icons.
--ar 3:4 --style raw
```

### 3.2 Expression Variations

| Emotion | Eye Change | Body Change |
|---|---|---|
| **Warm/Reassuring** | Crescent moons (happy squint) | Leaning slightly forward, arms open |
| **Firm/Scolding** | Wide open, pupils sharp | Hands on hips, head tilted down |
| **Concerned** | Eyes wide, pupils normal, slight furrow above | One hand to chest, leaning toward patient |
| **Exhausted** | Half-closed, eyes dim | Same as Win tired, but more controlled |
| **Amused** | One eye squinted, one normal (wink analog) | Head cocked, one hand on hip |

---

## 4. Intern Bright (The Foil)

### 4.1 Base Prompt

```
Low-poly 3D character, REPO game art style, robotic puppet medical student.
Bright white plastic body (newer, less worn than others) with
bright orange-red accent panels — slightly too vibrant (uncalibrated).
Large spherical head with oversized eyes — bigger than any other character.
Pupils are large and constantly shifting size (nervous energy).
Eyes wide open most of the time (eager/startled default).
No mouth. Small circular vents on cheeks (heavy breathing indicator).
Short, narrow torso — still growing into it.
Ball joints are tight, movements are jerky and overcorrected.
Backpack-shaped battery pack on back (extra energy storage).
Penlight on left temple is crooked — never straight.
Antenna: tall and straight, blinking yellow rapidly.
Hands are slightly too big for arms — fumbles frequently.
White coat is pristine (new) but sleeves are slightly too long.
--ar 3:4 --style raw
```

### 4.2 Expression Variations

| Emotion | Eye Change | Body Change |
|---|---|---|
| **Eager/Excited** | Maximum open, pupils dilated, bouncing | Hopping slightly, hands clasped |
| **Confused** | One eye bigger than other, head tilt 30deg | Scratching head with both hands |
| **Embarrassed** | Eyes smaller, looking down-left | Hands together in front, shoulders up |
| **Scared** | Wide open, vibrating pupils | Arms covering head, slight shake |
| **Proud moment** | Bright glow in eyes, standing tall | Chest out, hands on hips briefly |
| **Made a mistake** | Eyes shrink to dots, flickering | Head droops, arms hang limp |

---

## 5. Patient — Khun Pranee (Dengue, Grandmother)

### 5.1 Base Prompt

```
Low-poly 3D character, REPO game art style, robotic puppet elderly patient.
Dull cream plastic body, faded to yellow-beige with age.
Small spherical head, slightly dented on left side.
Eyes are smaller than medical staff — plastic has sag lines around them.
Pupils are pale grey, reduced mobility (tired).
No mouth. Small speaker grille on lower face (soft crackling voice).
Torso is short and round — stooped posture.
Ball joints are loose — arms rest in lap by default.
Wearing simple light purple patient gown (plastic texture overlay).
No accessories, no antenna — non-medical character.
Hands are simple mitts resting on a small round handbag icon.
Legs are short, barely reaching ground, sits by default.
Surface has cobweb-thin cracks throughout (life wear).
--ar 3:4 --style raw
```

### 5.2 Emotional States

| State | Visual |
|---|---|
| **Tired/Sick** | Eyes half-closed, dim pupils, slow blink |
| **Grateful** | Eyes form gentle crescents, faint warm glow |
| **Scared** | Eyes wide, pupils tiny, trembling |
| **Comforted** | Eyes soft, relaxed posture, slight head tilt toward speaker |

---

## 6. Patient — Nong Kan (Influenza B, Child)

### 6.1 Base Prompt

```
Low-poly 3D character, REPO game art style, robotic puppet child patient.
Smooth pale pink-white plastic body — pristine, no cracks.
Small head, but eyes are ENORMOUS — the largest in the cast.
Pupils are oversized, dark, with huge white catchlights.
Default expression: wide-eyed curious stare.
No mouth. Small round indentations on cheeks (dimple analogs).
Torso is a short cylinder — child proportions.
Ball joints are visibly small, limbs are short and chunky.
Wearing small patient gown with cartoon dinosaur print.
Holding a small teddy bear 3D model in left arm.
Antenna has a small toy helicopter blade attached (personal decoration).
Legs are short, feet are rounded nubs — sits with legs kicking.
--ar 3:4 --style raw
```

### 6.2 Emotional States

| State | Visual |
|---|---|
| **Happy/Curious** | Eyes wide, bouncing in place, arms waving |
| **Scared (needles)** | Eyes squeeze shut, pupils vanish, whole body rigid |
| **Crying** | Eyes form "X" shapes (cartoon pain), shoulder shake |
| **Sleeping** | Eyes become horizontal lines (zzz icons float up) |
| **Comforted** | Eyes soft half-crescents, hugging teddy tighter |

---

## 7. Patient — Khun Somchai (SLE, Teacher)

### 7.1 Base Prompt

```
Low-poly 3D character, REPO game art style, robotic puppet middle-aged patient.
Greyed white plastic body with faint beige undertones.
Head is normal-sized, slightly elongated.
Eyes have a distinctive heavy-lidded look — exhausted but alert.
Pupils are dark grey, normal size, steady gaze.
No mouth. Jaw area has fine vertical stress lines (years of dismissed
frustration — plastic wear from internal tension).
Torso is standard proportion, left shoulder joint slightly misaligned.
Wearing a faded blue button-up shirt (patient gown over it).
Hands clasped together in lap — white-knuckled grip.
Penlight: none (non-medical).
Antenna is bent backward (chronic fatigue metaphor).
One leg has a subtle wobble (joint inflammation visual cue).
--ar 3:4 --style raw
```

### 7.2 Emotional States

| State | Visual |
|---|---|
| **Defeated/Dismissed** | Eyes dim, head hung low, shoulders slack |
| **Anxious to be believed** | Eyes wide, leaning forward intensely, hands gripping chair |
| **Relieved (diagnosis found)** | Eyes soft, posture collapses into relaxation, light glow |
| **Hopeful** | Eyes slightly brighter, head raised, antenna straightens 10% |

---

## 8. Patient — Khun Rung (IDA, New Mother)

### 8.1 Base Prompt

```
Low-poly 3D character, REPO game art style, robotic puppet postpartum patient.
Pale white plastic with a faint chalky finish (anemia pallor).
Head is normal size, slightly drooping forward (exhaustion).
Eyes are large but half-covered by heavy upper lids.
Pupils are a pale, washed-out grey — low energy.
Dark circles painted beneath eyes (undereye shadow as plastic tint).
No mouth. Small slow-breathing indicator light on chest (faint pulse).
Torso is standard with a subtle bulge at midsection (postpartum).
Ball joints move slowly, with noticeable delay.
Wearing soft yellow patient gown.
Small bassinet icon on nearby table (baby visual).
Antenna is completely limp — hanging down like a wilted flower.
Holds a cup icon in both hands (iron supplement visual cue).
--ar 3:4 --style raw
```

### 8.2 Emotional States

| State | Visual |
|---|---|
| **Exhausted** | Eyes barely open, head listing, slow movements |
| **Validated/Heard** | Eyes widen slightly, slight color return to pupils, sits up |
| **Frustrated** | Eyes sharp, shoulders tense, one hand in fist |
| **Grateful** | Eyes form soft crescents, hand over heart area, gentle glow |

---

## 9. Patient — Khun Damrong (Flu A + COPD, Elderly)

### 9.1 Base Prompt

```
Low-poly 3D character, REPO game art style, robotic puppet complex patient.
Yellowed ivory plastic with visible oxidation patches.
Head is larger than normal (chronic illness swelling metaphor).
Eyes are recessed into deep sockets — shadowed.
Pupils are dull, slow-moving, with a faint blue-grey tint.
Heavy brow ridge — permanent grimace look.
No mouth. Chest area has a visible ribbed plastic texture (ribcage visible).
Torso is elongated — breathing difficulty visualized as a
slowly expanding/contracting cylinder.
Ball joints are stiff — creaking implied in movement.
Wearing oxygen cannula: thin plastic tube across face with
nasal prongs (only character with face accessory).
Shoulders are hunched permanently.
Antenna is broken — half missing, sparking faintly.
Sits in a small wheelchair model with IV pole attachment.
--ar 3:4 --style raw
```

### 9.2 Emotional States

| State | Visual |
|---|---|
| **Stable** | Slow steady breathing animation, neutral eyes |
| **Distressed** | Breathing speeds up (torso pumps faster), eyes wide, sparking antenna |
| **Relieved** | Breathing slows, posture softens, eyes close slowly |
| **Irritable** | Eyes narrow, head turns away, arms cross stiffly |

---

## 10. NPC Crowd — Hospital Staff & Generic Patients

### 10.1 Nurse Bot (Generic)

```
REPO-style nurse character, white + pastel pink body.
Standard spherical head, medium eyes with gentle curve.
Nurse cap with pink cross. Apron with two penlights.
Antenna with pink glow. Similar to Mali but simplified —
no name band, generic face, single color accent.
--ar 3:4 --style raw
```

### 10.2 Janitor Bot

```
REPO-style janitor character, faded grey-blue body.
Head is a short cylinder (flat-top). Single large eye (monocular).
Carries mop-bucket accessory. Sweat marks painted on forehead.
Wheels instead of feet. Antenna has a small mop-head decoration.
--ar 3:4 --style raw
```

### 10.3 Reception Bot

```
REPO-style receptionist character, white + lavender body.
Head is slightly diamond-shaped. Eyes are horizontal ovals.
Wears headset accessory. Chest has a pull-out keyboard tray.
Fingerless hands (flat paddles for typing).
Two antennas (twin communication rods).
--ar 3:4 --style raw
```

### 10.4 Generic Patient (Adult)

```
REPO-style patient character, dull beige body, smaller eyes
than medical staff (non-essential NPC distinction).
Simple patient gown, no accessories. Neutral face.
Head and body are undifferentiated — a single rounded shape.
--ar 3:4 --style raw
```

---

## 11. REPO-Style Props & Environment Prompts

### 11.1 Medical Props

```
REPO-style stethoscope: Grey plastic tube connecting two small
discs on arm, chestpiece has visible vibration rings.

REPO-style medical chart: Floating rectangular holographic slab
that appears in character's hand, pale blue with text lines
that scroll. Edges have slight pixelation.

REPO-style IV drip: Clear plastic bag (cylinder) with blue liquid,
thin tube connecting to patient's arm port. Drip animation:
one droplet falls per 2 seconds.

REPO-style wheelchair: Simple low-poly chair, two large wheels
with spokes, two small front wheels. Grey plastic, slightly
rusted. Footrests are simple bars.

REPO-style injection needle: Thick cartoonish syringe,
metal barrel, oversized plunger, needle is a short silver cone.
Liquid inside is colored per vaccine.
```

### 11.2 Hospital Environment (REPO Aesthetic)

```
Hospital room: Low-poly geometry, flat-shaded.
Walls are pale mint green tiles with visible grid lines.
Terrazzo floor: speckled pattern, slight reflective gloss.
Fluorescent ceiling light bars — flicker animation.
Single window showing simple sky gradient, no detail.
Bed: white block with rounded corners, grey railings.
Curtain: semi-transparent blue cylinder segments on rail.
All edges are slightly rounded. No textures — pure color
+ minimal shading. PS1-style fog in distance.
--ar 16:9 --style raw
```

### 11.3 Color Palette (Medical REPO)

```
Base whites: #F0F0F0 (clean), #E8E0D8 (aged), #D0C8B8 (worn)
Medical blues: #4A90D9 (Win accent), #1B5E8A (dark), #B8D4F0 (light)
Accent red: #D94A4A (armband, cross, alerts)
Green: #4A9E5E (Mali accent, cross)
Teal: #1A6B6B (Preecha accent)
Orange: #D97A2A (Bright accent, warnings)
Patient palette: #D4C8B8 (yellow-beige), #C8B8A8 (grey-beige)
Gowns: #B8A0D0 (purple), #D0D0A0 (yellow), #A0C8D0 (blue)
```

---

## 12. Application Notes

### 12.1 How to Use These Prompts

| Tool | Usage |
|---|---|
| **Midjourney** | Paste full prompt, use --ar 3:4 for portraits, --ar 16:9 for environments |
| **DALL-E 3** | Remove --ar and --style flags, use natural language framing |
| **Stable Diffusion** | Prepend with "REPO game style" in negative prompt: "realistic, detailed face, mouth, fingers" |
| **Blender reference** | Use prompts as modeling briefs — each detail maps to a 3D blockout decision |

### 12.2 Key Design Constraints

1. **No mouth** — all expression is in the eyes and body language
2. **Low-poly** — keep polygon count visible and intentional (PS1 homage)
3. **Ball joints** — every limb connection is a visible sphere
4. **Wear matters** — more experienced characters have more cracks and scuffs
5. **Antenna = emotional barometer** — straight/up = good, bent/drooping = bad, sparking = critical
6. **Medical staff have penlights** — patients do not (visual class distinction)
7. **Scale variation** — medical staff are consistent height; patients vary (child, elderly, seated)

### 12.3 Animation States (Common Across All Characters)

```
Idle: Gentle bob up-down (~2px), slight sway
Listen: Head tilt toward speaker, eyes fixed
Think: Eyes look up-right, hand to chin area
Speak: Antenna light pulses, chest speaker grille glows
Walk: Floaty glide, legs move but feet don't quite touch (puppet string feel)
React: Whole-body jolt, eyes snap to new direction
Damage: Crack appears on body, eye flickers, antenna sparks
Death: Eyes go dark (two horizontal white lines = shutdown), body goes limp
```
