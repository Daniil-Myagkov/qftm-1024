# QFTM-1024 (v8.0)

**Quadrotomy Factor Typology Model** — a scientific personality typing system built on the Big Five (IPIP-NEO facets), producing **1024 unique profiles** instead of MBTI's 16. Includes a built-in test, a dynamics calendar, procedural cat avatars, nine compatibility formulas (UF-1…UF-10) and the EDC-3 life-priority calculator.

The Only Typology System with Near-Absolute Uniqueness
QFTM-1024 is the only test in the world that generates a mathematically unique psychological fingerprint. When combining the core personality profile with all additional modules (Life Priorities, Attachment, Partner Warmth, and Gratitude), the system yields exactly 167,385,497,600,000 (over 167 trillion) distinct identity combinations.

Statistically, this guarantees a 99.9% probability that your complete profile string has never existed before and will never be duplicated by anyone else on Earth.
Why order matters:
In QFTM-1024, shifting even two priorities creates an entirely different person. For example:
DHCW-R * SP/HO/PA/SX/GR/BD/MN/CA/FR/ST/CH * SE-4 * F-LA-1 * KLP and
DHCW-R * SP/HO/PA/SX/GR/BD/MN/CA/ST/FR/CH * SE-4 * F-LA-1 * KLP (Social and Friends swapped)

These are two fundamentally different psychological profiles. Furthermore, changing just the final gratitude metric alters the relationship potential completely:
... * CA/ST/FR/CH * SE-4 * F-LA-1 * ARL — The exact same structural profile, but deeply appreciative of the present.
When calculating compatibility between two such unique individuals, the number of possible pair dynamics reaches the scale of quintillions - ten to the twenty-eighth power. You aren't just getting a type; you are getting your exact coordinates in the human spectrum.

🌐 **Live demo:** https://Daniil-Myagkov.github.io/qftm-1024/
🔖 **Current version: 8.0**

---

## 🔤 How the 1024 types are built: letters & ranges

Unlike MBTI, where you are either "Introvert" or "Extravert" (a dichotomy), QFTM-1024 cuts every trait into **4 exact zones (quadrotomy)**.

Your code (e.g. `INLP-Z`) has 5 letters. Each letter maps to a numeric range (0–100) from the IPIP-NEO-120 result.

### 1. Extraversion (E) — Energy
*Where you recharge: people or solitude.*

| Letter | Range | Meaning |
| :---: | :---: | :--- |
| **I** | **0–30** | **Introvert.** Energy accumulates in solitude. Social rituals drain. |
| **D** | **31–50** | **Reserved.** Prefers a narrow circle. Selective communication. |
| **A** | **51–70** | **Ambivert.** Flexibly switches between solitude and company. |
| **E** | **71–100** | **Extravert.** Energy from people, likes being the center of attention. |

### 2. Openness (O) — Perception
*How you process information: facts or ideas.*

| Letter | Range | Meaning |
| :---: | :---: | :--- |
| **S** | **0–30** | **Sensor.** Focus on facts, traditions, concreteness. |
| **M** | **31–50** | **Materialist.** Values practicality, but not alien to novelty. |
| **H** | **51–70** | **Hybrid.** Balance between earthly and abstract. |
| **N** | **71–100** | **Intuitive.** World of ideas, imagination and concepts. |

### 3. Agreeableness (A) — Attitude
*How you deal with others: logic or empathy.*

| Letter | Range | Meaning |
| :---: | :---: | :--- |
| **T** | **0–30** | **Thinker.** Cold logician, direct, systemic. |
| **L** | **31–50** | **Logician.** Rationality first, but not harsh. |
| **C** | **51–70** | **Chameleon.** Adapts communication style to the environment. |
| **F** | **71–100** | **Empath.** Sincere care, altruism, harmony. |

### 4. Conscientiousness (C) — Organization
*How you structure life: order or freedom.*

| Letter | Range | Meaning |
| :---: | :---: | :--- |
| **W** | **0–30** | **Wanderer.** Lives outside schedules, prefers freedom and flexibility. |
| **P** | **31–50** | **Irrational.** Flexible, dislikes frames, but not completely careless. |
| **U** | **51–70** | **Universal.** Can be disciplined and relaxed. |
| **J** | **71–100** | **Rational.** Strict self-discipline, plans, order. |

### 5. Neuroticism (N) — Stability
*How you react to stress: calm or emotions.*

| Letter | Range | Meaning |
| :---: | :---: | :--- |
| **B** | **0–30** | **Balanced.** Stable, stress-resistant. |
| **R** | **31–50** | **Reactive.** Moderate anxiety, adequate stress response. |
| **Z** | **51–70** | **Sensitive.** Deep experiences, prone to reflection. |
| **V** | **71–100** | **Volatile.** High emotionality, mood swings. |

---

## 🧠 How the compatibility formulas work (plain language)

The compatibility engine takes your 5 axes and runs them through research-grounded filters.

### The base five formulas (UF-1 … UF-5)

| Formula | Name | What it measures (plain words) |
| :--- | :--- | :--- |
| **UF-1** | **Value similarity** | How alike you are on what matters. The system checks whether your Kindness (A) and Curiosity (O) match. Nuance: matching on Neuroticism (N) is **not rewarded**. Two anxious people are not "soulmates" — that is a time bomb. |
| **UF-2** | **Complementarity** | Do your differences help? One brings energy (E), the other structure (C). If one leads and the other supports, the score grows. If both pull the leadership blanket, conflict appears. |
| **UF-3** | **Stress resilience** | Does the pair have enough "armor" for bad days? It takes your shared ability to calm down (low N) plus the buffer of the weaker partner's Kindness (A) and Discipline (C). |
| **UF-4** | **Relationship repair** | Who makes peace first after a fight? The heaviest formula (25% weight). It looks for a "repairer" (kind + disciplined) and an "acceptor". If at least one person can fix a conflict, the relationship survives. |
| **UF-5** | **Life compatibility** | Are you building the same life? Do your habits (C), social rhythm (E) and worldviews (O) fit? The worst mismatch sets the ceiling: a pedantic homebody plus a chaotic party-lover means daily life will erode the love. |

### Experimental modules (UF-6 … UF-9) — new in v7.0+

*   **UF-6 — Energy alignment (EDC):** compares your 11 life priorities. If Partner is #1 for both — a huge bonus.
*   **UF-7 — Attachment (ATT):** 16 subtypes (SE/PR/DS/FE × 1–4). The PR×DS trap (anxious + avoidant) lowers the score.
*   **UF-8 — Household (HAB):** snoring, smoking, alcohol, chronotype. A value clash (drinks vs doesn't drink) hits the score hardest.
*   **UF-9 — Partner warmth (LOP):** 16 subtypes (LA/SC/CD/SU × 1–4) plus a priority prefix (T/L/C/F). A "Laser" (all warmth to their own) pairs well with a "Sun", but a "Showcase" (kind to everyone, cold at home) is the worst pattern.
*   **UF-10 — Appreciate Reality Keep Love (ARKL): Measures the ability to value what you already have. Unlike other formulas that check structural fit, this checks your emotional baseline. A partner who cannot appreciate the present drags the relationship down regardless of how well your personalities match on paper.
ARL (Appreciate Real Life): Master of the present. Deeply values reality, people, and every lived day. The strongest stabilizer in a pair.
RKL (Respect, Keep, Love): Conscious guardian. Cherishes what they have but sometimes forgets to sincerely enjoy small things.
KLP (Keep Looking for Peace): Observer. Understands the value of stability but is still searching for inner balance; prone to taking things for granted.
LFC (Lost Focus on Current): Eternal wanderer. Too fixated on the past or future to see the value of what exists right now. High risk factor for any pair.
*   **A complete QFTM-1024 identity string combines all layers: Type * Life Priorities (EDC) * Attachment (ATT) * Partner Warmth (LOP) * Gratitude (ARKL):

DHCW-R * SP/HO/PA/SX/GR/BD/MN/CA/FR/ST/CH * SE-4 * F-LA-1 * KLP

Why order matters in the EDC stack:
The priority stack is strictly ordered. Swapping any two domains creates a different personality profile because it changes the mathematical weight of life values.

---

## 🔗 UF-7 · ATT: the 16 attachment subtypes

ATT measures two axes — **ANX** (rejection anxiety) and **AVO** (avoidance of closeness) — and places you in one of 4 styles. The digit **1–4** is severity: how far your axes are from the neutral 50. **1 = strongly expressed, 4 = borderline** (right at the zone edge, can slide under stress).

### SE — Secure / stable (low anxiety, low avoidance)

| Code | Plain meaning | In real life |
| :---: | :--- | :--- |
| **SE-1** | Deep secure: trust is a default setting, not an achievement. | Partner is away for weeks — they video-call calmly, do their work, and don't check "last seen". After a fight: "let's solve it" the same evening. |
| **SE-2** | Secure: stable trust with occasional doubts that get talked through. | A late reply triggers one check-in message, then they let it go without replaying scenarios. |
| **SE-3** | Mildly secure: mostly safe, but needs slightly more reassurance or alone-time than average. | Loves cuddling, yet also books a quiet evening alone; after a tense day asks "are we okay?" once — and accepts the answer. |
| **SE-4** | Borderline secure: sits at the edge of the zone; under heavy stress may slide into anxious or avoidant habits. | Fine in calm months; during exam or deadline season becomes clingy or disappears into the cave. |

### PR — Anxious / closeness-seeking (high anxiety, low avoidance)

| Code | Plain meaning | In real life |
| :---: | :--- | :--- |
| **PR-1** | Extreme preoccupied: the relationship is the whole weather system; every pause reads as rejection. | Sees "read, no reply" and cannot work for the rest of the day; reconciles at any cost, even at the price of self-respect. |
| **PR-2** | Preoccupied: needs frequent confirmation of love; tracks the partner's moods like a meteorologist. | Asks "do you still love me?" several times a week; cannot fall asleep after an unresolved argument. |
| **PR-3** | Mildly preoccupied: worry shows as small checks and questions, not panic. | Rereads the chat, notices a tone shift instantly, but can self-soothe after ten minutes. |
| **PR-4** | Borderline preoccupied: anxiety flickers only under real threat — illness, distance, a new job, an ex appearing. | Calm for months; when the partner travels for a week, starts overthinking every short message. |

### DS — Avoidant / distancing (low anxiety, high avoidance)

| Code | Plain meaning | In real life |
| :---: | :--- | :--- |
| **DS-1** | Extreme dismissing: a fortress of self-sufficiency; tenderness feels like a trap. | After a very intimate evening goes silent for two days; "I love you" is replaced by "I fixed the shelf". |
| **DS-2** | Dismissing: handles problems alone by default; shares feelings late or never. | Tells the partner about a terrible week a week later: "it's fine already, why talk about it". |
| **DS-3** | Mildly dismissing: independent but reachable; opens up in safe doses with trusted people. | Hugs on their own initiative, yet deep talks happen only on long walks, side by side, not face to face. |
| **DS-4** | Borderline dismissing: mostly open, but shuts down under specific triggers — tears, criticism, "we need to talk". | An engaged, warm partner until someone cries — then goes flat, logical and unreachable for an hour. |

### FE — Anxious-avoidant / fearful (high anxiety, high avoidance)

| Code | Plain meaning | In real life |
| :---: | :--- | :--- |
| **FE-1** | Extreme fearful: wants closeness and flees it in the same hour; push–pull storms; trust wounded in the past. | Begs the partner to stay, then accuses them of suffocating; breaks up and reconciles within one month. |
| **FE-2** | Fearful: approach–avoidance cycles; hot and cold weeks; hypervigilant to signs of betrayal. | Plans a romantic weekend, then cancels because "something felt off" and needs three days alone. |
| **FE-3** | Mildly fearful: ambivalence shows as hesitation, not storms. | Says "I love you" and immediately changes the subject; types a message, deletes it, sends a sticker instead. |
| **FE-4** | Borderline fearful: mostly organized, but old wounds flare in specific situations — jealousy triggers, anniversaries of loss. | Stable for years until the partner mentions an ex — then a spiral of questions and withdrawal for a day. |

**Pair logic:** SE×SE is the maximum; **PR×DS is the classic pursue–withdraw trap** (the minimum); DS×DS is detached stability; FE×FE is chaos. Mild subtypes (3–4) soften both bonuses and penalties.

---

## 💘 UF-9 · LOP: the 16 warmth subtypes

LOP measures **where** warmth flows: **W** = warmth to the partner, **O** = warmth to people outside the close circle. Two derived numbers decide the quadrant: **P = W/(W+O)** (partner's share of your warmth) and **L = (W+O)/2** (overall warmth level). The **2× rule**: if one scale exceeds the other twofold or more (and L ≥ 35), you are on the conflict line (Laser/Showcase); otherwise on the norm line (Cold/Sun). The digit **1–4** is intensity.

### LA — Laser 🔦 (warmth concentrated on the partner)

| Code | Band | Plain meaning | In real life |
| :---: | :---: | :--- | :--- |
| **LA-1** | P ≥ 90% | Fanatical laser: 90–100% of warmth goes to the partner; the outside world gets a polite minimum. | Declines friends' invites because "we had plans" (they didn't); the phone's pinned chat is the partner; hobbies slowly fade to couple-hobbies. |
| **LA-2** | P 80–89% | Concentrated laser: partner first, a couple of close people second. | Helps a friend only if it doesn't clash with the partner's evening; remembers the partner's coffee order better than their mother's birthday. |
| **LA-3** | P 73–79% | Diluted laser: a warm circle exists, but the partner is clearly first. | Celebrates friends' birthdays, yet the last piece of cake is always carried home "for us". |
| **LA-4** | P 67–72% | Soft laser: partner priority is noticeable but not absolute; social life stays alive. | Goes to the party, leaves early "because she's waiting at home" — and is happy about it. |

### SC — Showcase 🎭 (kind to everyone except the partner)

| Code | Band | Plain meaning | In real life |
| :---: | :---: | :--- | :--- |
| **SC-1** | P ≤ 10% | Total showcase: 90–100% of warmth flows outward; the partner gets leftovers and the sharpest tone. | The soul of the company, beloved by neighbors; at home — silence and sarcasm; the spouse learns big news last, from stories. |
| **SC-2** | P 11–20% | Showcase: home is a service zone, not a warmth zone. | Coaches a colleague through a divorce at 2 a.m.; answers the partner's feelings with "don't make it up, it's nothing". |
| **SC-3** | P 21–27% | Mild showcase: the partner gets moments of warmth, but between them the public comes first. | Cancels a date night because a coworker asked for help moving; the partner's request waits in queue behind strangers'. |
| **SC-4** | P 28–33% | Borderline showcase: warmth slightly favors others; the partner feels "one of many". | Bakes a pie for the office, orders delivery for the anniversary; compliments the neighbor's kids more than the partner's work. |

### CD — Diffuse cold ❄️ (little warmth anywhere)

| Code | Band | Plain meaning | In real life |
| :---: | :---: | :--- | :--- |
| **CD-1** | L ≤ 12 | Absolute cold: warmth near zero everywhere; relationships are functional contracts. | Family like roommates: bills split, chores scheduled, "I love you" never said, holidays formal photos. |
| **CD-2** | L 13–22 | Deep cold: rare flashes of warmth that fade fast. | Can hug once a month after great news; otherwise two parallel lives under one roof. |
| **CD-3** | L 23–30 | Moderate cold: polite, cooperative, but touch and warm words are scarce. | Excellent co-parents and co-managers of the household, poor lovers; gratitude shown by actions only. |
| **CD-4** | L 31–34 | Borderline cold: warmth exists but below the "sun" threshold; can thaw with a safe, patient partner. | Quiet tenderness in small acts — made tea, fixed the shelf, warmed the car — but never in words. |

### SU — Sun 🌞 (warm to the partner and to the world)

| Code | Band | Plain meaning | In real life |
| :---: | :---: | :--- | :--- |
| **SU-1** | L > 85 | Full sun: warmth floods the partner and the world; the house is an open hearth. | Hosts friends' kids for weekends, remembers the courier's name, and still leaves the partner a handwritten note every morning. |
| **SU-2** | L 76–85 | Bright sun: generous warmth everywhere, partner clearly included. | Organizes family dinners and volunteers at school; hugs the partner in the kitchen between courses. |
| **SU-3** | L 66–75 | Warm sun: steady warmth to close ones, decent kindness outward. | Helps neighbors carry groceries, listens to the partner over tea with the phone face-down. |
| **SU-4** | L 35–65 | Soft sun: moderate, even warmth; not fiery but reliable. | Says warm words a few times a week, tips generously, calls mom on Sundays; the partner never doubts being loved, just isn't drowned in it. |

### The priority prefix (H): T / L / C / F

LOP also reads **H** — how often you actually choose the partner in hard forced choices. H adds a prefix to the code:

| Prefix | H range | Meaning |
| :---: | :---: | :--- |
| **T** | 0–30 | Partner is **not** a priority in costly decisions. |
| **L** | 31–50 | Partner below the middle when things compete. |
| **C** | 51–70 | Partner prioritized in most conflicts of interest. |
| **F** | 71–100 | Partner **first**, even at a real cost to career, friends or rest. |

Full LOP code example: **`F-LA-2`** = a concentrated laser who also behaves like a laser under pressure. In the pair score the prefix carries **65%** of the weight and the quadrant **35%**: F×F is the best match, **F×T is the worst** (one invested everything, the other nothing), T×T is cold but symmetrical.

---

## 🧭 EDC-3: the 11 life priorities

EDC (Energy Domain Calculator) shows where your life energy goes **right now**. These are not personality traits — they are your current values.

| Code | Domain | What it means |
| :---: | :--- | :--- |
| **BD** | **Body** | Health, sleep, sport, feeling good. "I feel alive when my body is in order." |
| **CA** | **Career** | Work, status, recognition, professional growth. "My job is part of my identity." |
| **MN** | **Money** | Income, safety cushion, comfort, freedom of choice. "Money is security." |
| **SP** | **Partner** | Romantic love, intimacy, closeness with one person. "A loving partner is the center of happiness." |
| **PA** | **Parents** | Bond with parents, roots, family traditions, duty to elders. |
| **CH** | **Children** | The children theme (existing, wanted, or declined). Meaning, continuation, or freedom from it. |
| **FR** | **Friends** | Close trusted circle, shared history, support. "My friends are my pillar." |
| **ST** | **Social** | Networking, parties, new acquaintances, being part of the scene. |
| **HO** | **Hobby** | Rest, joy, personal time, flow. "My hobby is how I reboot." |
| **GR** | **Growth** | Self-knowledge, therapy, learning, mental development. |
| **SX** | **Sex** | Physical desire, passion, frequency, sexual satisfaction. |

### Example stack (UF-6)

After EDC-3 you get a ranked list of 11 codes. Rank 1 is your "supercore", rank 11 is your "main enemy".

**Example stack:**
`SP / MN / CA / BD / SX / HO / PA / ST / FR / CH / GR`

**How to read it:**
1.  **SP (Partner)** at #1 — love and the relationship are the main life priority.
2.  **MN (Money)** and **CA (Career)** at #2–3 — financial security is critical.
3.  …
4.  **GR (Growth)** at #11 — self-analysis is not a priority right now.

In **UF-6** this stack is compared with the partner's. If both have `SP` at #1 — that is the strongest compatibility bonus in the model.

---

## ⚖️ Compatibility case studies

### Case 1: EHLJ-B × INCP-Z
**Base QCI: 57.729 — "Warm Norm"**

*   **EHLJ-B:** Extravert, Hybrid, Logician, Rational, Balanced.
*   **INCP-Z:** Introvert, Intuitive, Chameleon, Irrational, Sensitive.

**Why the score is high (57.7):**
1.  **Perfect complementarity (UF-2):** the classic "opposites attract". E (gives charge) + I (stores it) = balance. J (plans) + P (adapts) = one builds the frame, the other fills it with flexibility.
2.  **Stability (UF-3):** both have low/mid neuroticism (B and Z). Together they create a safe harbor.
3.  **Repair (UF-4):** L (Logician) can negotiate without drama, C (Chameleon) can adjust. Conflicts are extinguished quickly.

**Verdict:** an "Anchor and Sail" union. The differences work **for** the pair.

### Case 2: DSTW-V × INCP-Z
**Base QCI: 32.537 — "Friction Zone"**

*   **DSTW-V:** Reserved, Sensor, Thinker, Wanderer, Volatile.
*   **INCP-Z:** Introvert, Intuitive, Chameleon, Irrational, Sensitive.

**Why the score is low (32.5) even though both are introverts:**
1.  **Neuroticism catastrophe (UF-3, UF-4):** V (Volatile) is emotional swings; Z (Sensitive) is deep vulnerability. V's outbursts constantly injure Z. The pair has **no calm buffer**.
2.  **Perception conflict (UF-1, UF-5):** S (Sensor) lives by facts, N (Intuitive) by ideas. They literally have **nothing to talk about** at depth. Their worlds do not intersect.
3.  **Chaos × chaos (UF-2, UF-5):** W (Wanderer) + P (Irrational) = **no structure** in the pair. Nobody pays the bills on time; daily life collapses.
4.  **Cold repair (UF-4):** T (Thinker) tries to "fix" things with logic; Z feels attacked. Repair never happens, resentment accumulates.

**Verdict:** introversion here does not save the pair — it worsens things. They suffer silently in different corners.

---

## 🎮 Mini-games & brain training

QFTM-1024 is not only tests — it is an ecosystem for training cognitive skills. All games **save your records** in the browser (localStorage) and let you compete with yourself or friends, binding results to your cat.

### 🧠 Schulte Table
*   **What it is:** a classic speed-reading and peripheral-vision trainer. Find numbers 1…N in order as fast as you can.
*   **Why it helps:** trains sustained concentration, teaches you to ignore distractors and widens your visual span. Useful for students and anyone processing large amounts of information.
*   **QFTM features:** grid sizes 3×3 to 12×12, a red fixation dot to train gaze anchoring, millisecond timer, per-cat and per-size leaderboards.

### 🎨 ColorMemory
*   **What it is:** a Simon-style game. Watch a sequence of flashing tiles and repeat it.
*   **Why it helps:** trains short-term visual memory and reaction speed; each level lengthens the sequence.
*   **QFTM features:** 3 speed modes, sound notes, best-level record persisted per device.

### 🔷 ColorShape
*   **What it is:** a 60-second attention sprint. A target object is shown (e.g. "Red Circle"); pick the matching color or shape among four unique options.
*   **Why it helps:** trains cognitive flexibility and rapid task switching; teaches the brain to filter visual noise instantly.
*   **QFTM features:** 60-second timer, +20 per correct answer, −10 per mistake, global leaderboard.

**Records:** your best results are stored automatically on the device and can be exported to JSON so they survive a browser change.

---

## 🐱 Cats & the dynamics calendar

### Named cat cards
Each of the 1024 profiles generates a unique procedural cat. Coat color, ear shape, face expression and the held object all derive from your scores.
*   **Personalization:** you can stamp your own name (or a character's name) onto the cat card.
*   **Export:** download the picture as a high-quality PNG or copy it to the clipboard for messengers.
*   **Sharing:** the cat link encodes its code — send it to a friend and they see exactly the same companion.

### 📅 Personality evolution calendar
Personality is not static. We change with experience, age and circumstances.
*   **How it works:** every time you take the IPIP-120 test, the result is saved into the calendar bound to the month.
*   **Visualization:** see how your code changed over time (e.g. you were `INLP-R`, became `INCP-Z`).
*   **Graphs:** plot any of the 30 Big Five scales across months to see whether your anxiety grew this year or your openness widened.

---

## Features

*   📝 **Built-in 120-item test** — IPIP-NEO-120 adaptation, 1–5 Likert scale, scored in-browser into 30 facets and 5 domains.
*   ⚡ **Quick mode** — 5 sliders for instant typing.
*   📋 **Full mode** — manual entry of all 30 facet scales.
*   📅 **Dynamic calendar** — month-by-month profile history with evolution graphs.
*   📈 **30-scale graph** — overlay any subset of facets across months.
*   🧬 **16 families explorer** — interactive map of all 1024 profiles.
*   🐱 **Procedural cat avatars** — a unique cat per code, with name stamping and PNG download.
*   🧭 **EDC-3 — Energy Domain Calculator** — 110 forced choices plus commitment and sacrifice rounds.
*   ❤️ **Compatibility module (v7.2)** — the full relationship arsenal (UF-1…UF-9).
*   🧠 **Schulte table** (3×3 … 12×12) with timer and records.
*   🎮 **Mini-games** — ColorMemory and ColorShape for memory and attention training.
*   🌍 **5 languages** — English, Русский, Español, Français, 中文.
*   📱 **Mobile-first** — fully responsive, Android-friendly single-file SPA.
*   🔒 **Privacy by design** — no servers. All data lives only in your `localStorage`.
*   🌾 **New! UF-10 · ARKL** — A test of how much you value what you have
*   🚢 Added a "Sea Battle" mode for up to nine players, featuring personal cats, diplomacy, and various other gameplay modes.
*   🎨 New website themes have been added: Synthwave, Vaporwave, Ocean, and Christmas—plus one unique theme that unlocks only after completing the Schulte tables in under 10 seconds.

## How to use

1.  Open the live demo link in any browser.
2.  Go to the **📝 Test 120** tab and answer all 120 statements honestly.
3.  Press **🧭 EDC** in the header to map your life-priority stack.
4.  Go to **❤️ Compatibility**, enter two codes and press **Calculate**.
5.  Tick the **UF-6…UF-9** checkboxes for the deep analysis layers.
6.  Download the **📥 Couple card PNG** or your named cat card.
7.  Play the mini-games and set records!

## License & authorship

© 2026 **Daniil Vasilievich Myagkov** (Мягков Даниил Васильевич). All rights reserved.

You may host and share this unmodified file with the intact authorship notice. Commercial use requires written permission from the author.

---

*Built because typology deserves better than 16 boxes.*
