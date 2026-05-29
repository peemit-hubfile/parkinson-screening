# 🧠 NeuraScreen — Full Prompt Suite

> **Usage:** Always send `00_MASTER_PROMPT.md` first to establish context.
> Then send any of the prompts below independently — each is self-contained.

---

## Table of contents

1. [Design system & landing page](#prompt-1-design-system--landing-page)
2. [Auth, consent & role routing](#prompt-2-auth-consent--role-routing)
3. [Test 1: Questionnaire (20 items)](#prompt-3-test-1--questionnaire)
4. [Test 2: Voice analysis](#prompt-4-test-2--voice-analysis)
5. [Test 3: Handwriting + Spiral](#prompt-5-test-3--handwriting--spiral)
6. [Test 4: Finger tap](#prompt-6-test-4--finger-tap)
7. [Test 5: Tremor analysis](#prompt-7-test-5--tremor-analysis)
8. [Test 6: Gait analysis](#prompt-8-test-6--gait-analysis)
9. [Results screen & multi-modal fusion UI](#prompt-9-results-screen)
10. [Dashboard for medical staff](#prompt-10-dashboard)
11. [AI/ML inference service](#prompt-11-aiml-service)
12. [LINE LIFF integration](#prompt-12-line-liff)

---

## Prompt 1 — Design system & landing page

```
TASK: Build the foundational design system + landing page for NeuraScreen.

DELIVERABLES:
1. Tailwind config extending the CSS variables from master prompt
2. `<GlassCard>`, `<RiskBadge>`, `<TestProgressRing>`, `<PulseDot>`, `<LangToggle>`, `<VoiceOverButton>` components in packages/ui
3. A landing page at `/` (apps/self-screening) with sections:
   - Hero: Bold serif headline (Fraunces), animated gradient mesh background, breath-rhythm pulse
   - "How it works" — 6 test cards in a horizontal scroll with sticky descriptions
   - Trust strip: logos of Chulalongkorn, Faculty of Medicine, partners (use placeholders)
   - Stats counter: "X people screened this month" — count-up on view
   - CTA: "เริ่มคัดกรอง / Start screening" — leads to /onboarding

UX INNOVATIONS REQUIRED:
- Hero headline uses Fraunces opsz axis: 144 weight at hero scale, smoothly transitioning to 48 at smaller breakpoints via font-variation-settings
- "Living gradient" background: animate 4-blob radial mesh with 30s loop, NOT a static image
- Each test card has a unique micro-illustration (use Lucide icons creatively + CSS, not stock illustrations)
- Trust indicators use real ISO badges (CSA-STAR, ISO 27001, ISO 27018) — these are TOR requirements
- Language toggle: NOT a flag dropdown — a typographic toggle "TH / EN" that flips with spring physics
- Footer mentions "เครื่องมือคัดกรอง — ไม่ใช่การวินิจฉัยทางการแพทย์" in a dignified way, not buried

CONSTRAINTS:
- Lighthouse score ≥ 95 on all axes
- First Contentful Paint < 1.2s on 4G
- Total page weight < 250KB (excluding fonts)
- Fonts use font-display: swap, preload only the display weight

DO NOT:
- Use purple gradients
- Use stock medical photos (people in white coats etc.)
- Use the words "revolutionary", "cutting-edge", "AI-powered" in copy
- Center-stack everything — use editorial asymmetric layout
```

---

## Prompt 2 — Auth, consent & role routing

```
TASK: Build authentication + PDPA-compliant consent flow + role-based routing.

CONTEXT: Three user types share one platform:
- "citizen" (default, can register or guest)
- "vhv" (อสม., needs invite code from รพ.สต.)
- "clinician" (needs verified medical license + clinic invitation)

DELIVERABLES:

1. ASP.NET Core endpoints:
   POST /auth/register/citizen     (email or phone OTP)
   POST /auth/register/guest       (anonymous, returns temp token)
   POST /auth/login                (multi-role, returns role-scoped JWT)
   POST /auth/login/line           (LINE LIFF login)
   POST /consent/grant
   POST /consent/withdraw
   GET  /consent/history
   GET  /me

2. PostgreSQL schema:
   - users (id, role, email_hash, phone_hash, line_user_id, created_at)
   - user_profiles (user_id FK, encrypted_name, encrypted_address, dob, sex, occupation)
   - consents (id, user_id, purpose, version, granted_at, withdrawn_at, ip_hash, user_agent_hash)
   - audit_log (id, actor_id, action, resource_type, resource_id, ip_hash, ts)

3. Frontend flows:
   /onboarding — 4 steps with progress dots: Welcome → Identify → Consent → Ready
   /login — minimal, supports email/phone OTP, LINE, and "continue as guest"
   /me/consent — view + withdraw consents granularly

UX INNOVATIONS:
- Consent screen is NOT a wall of text — it's an interactive "What we collect / what we do / what you control" three-column reveal. User must tap each column to expand and acknowledge before next.
- Each consent purpose has a plain-language summary + technical detail on tap (collapsible)
- Granted consents show as glass cards on /me/consent with a slide-to-revoke gesture (with confirmation)
- Audit log viewer for the user — "see who has accessed your data" (transparency = trust)

PDPA REQUIREMENTS (TOR 1.6, 2.10.2):
- Separate consent for: (a) screening usage, (b) research data use, (c) sharing with my doctor, (d) anonymized aggregate stats
- Version every consent text; if updated, re-prompt
- Withdrawal is reversible (within 30 days) but takes effect immediately
- Provide downloadable JSON of all user data (Right to Data Portability)
- Provide "delete all my data" with 7-day cooling-off period

CONSTRAINTS:
- Passwords: Argon2id only
- OTP: 6 digits, 5min TTL, 3 attempts max
- JWT: 15min access + refresh token rotation
- All endpoints rate-limited (sliding window in Redis)
```

---

## Prompt 3 — Test 1 — Questionnaire

```
TASK: Build the 20-item Parkinson's screening questionnaire as a delightful, paced experience — NOT a long form.

CONTEXT: Based on PD-NMS (Non-Motor Symptoms) and MDS-UPDRS Part I. Questions cover:
- Sleep (REM sleep behavior disorder, restlessness)
- Smell (hyposmia)
- Bowel (constipation)
- Mood (depression, anxiety, apathy)
- Cognition (memory, concentration)
- Autonomic (sweating, dizziness, urinary urgency)
- Sensory (pain, vision)
- Motor warning signs (handwriting smaller, voice softer, slowness noticed by others)

DELIVERABLES:

 Frontend at /screening/questionnaire:
   - ONE question per screen — generous whitespace, large readable text
   - Progress: a horizontal segment bar of 20 dots at top, current pulsing
   - Question typography: 28-32px Fraunces serif (calming, reads like a magazine)
   - Answer options as large glass cards (min 64px tall), tap-friendly
   - "Back" button always visible, "Skip" available with reason capture
   - Swipe-left for next on mobile (with visible button still)
   - Auto-save every answer to local IndexedDB + sync to server


UX INNOVATIONS:
- "Tone calibration" first screen: shows 3 sample answers ("never / sometimes / always") and asks user to confirm they understand. This drastically improves answer reliability with elderly users.
- For frequency questions, instead of "Always/Often/Sometimes/Rarely/Never" labels, use VISUAL frequency dots (5 dots filling) + label. Reduces translation cognitive load.
- "I'm not sure" is a first-class option on every question, with a helper tooltip "It's okay to be unsure. We'll factor this in."
- Caregiver-mode wording switch: if caregiver toggled on, question rephrases automatically: "Have YOU experienced..." → "Has THE PERSON experienced..."
- After 5, 10, 15 questions, a "breathing card" appears: "Doing great. Take a breath." — reduces fatigue
- A "voice mode" lets user listen to the question + answer by saying "yes/no" or tapping. Uses Web Speech API recognition (Thai + English).
- Domain transitions are visualized: "Now let's talk about sleep" with a soft scene change animation

ACCESSIBILITY:
- Each question announces via aria-live
- Tap targets 72px minimum on questionnaire (even larger than baseline)
- Font size adjustable via top-bar +/- control (persists across session)
- High-contrast mode toggle

SCORING:
- Compute per-domain subscore + overall risk band
- Do NOT show numeric score to user. Show qualitative bands:
   "Low concern" / "Some signs present" / "Several signs present — see a doctor"
- Show TOP 3 contributing domains in a Sankey-style mini visualization

ML PIPELINE TIE-IN:
- On submit, POST raw answers (not just score) to /api/ai/questionnaire/predict
- ML returns: { risk_score, confidence, shap_top_features }
- Frontend stores both human-scored bands and ML probability for analysis
```

---

## Prompt 4 — Test 2 — Voice analysis

```
TASK: Build voice screening — captures 3 sub-tasks and uploads for ML analysis.

CONTEXT: PD voice signatures include hypophonia (soft voice), monotone prosody, breathy quality, articulation imprecision. We capture three task types to cover all sub-units:

1. SUSTAINED PHONATION: Hold "ahhhh" steady for 5s
2. DIADOCHOKINETIC (DDK): Say "พา-ทา-คา" (pa-ta-ka) as fast as possible for 10s
3. READING TASK: Read a standardized Thai paragraph (~30s)

DELIVERABLES:

1. Frontend /screening/voice with three sub-screens:

   PRE-TEST:
   - Mic permission request (use Permissions API, fallback gracefully)
   - Environment check: 3-second ambient noise sample → reject if SNR < threshold
   - Distance calibration: "Hold phone at arm's length, ~30cm from mouth"
   - Volume calibration: "Say 'hello' — adjust until the meter glows teal"

   TASK 1 — SUSTAINED PHONATION:
   - Animated breathing guide: a teal orb that inflates over 2s before recording
   - During recording: real-time waveform centered, glass-bordered
   - "Hold it steady..." with a pitch-stability indicator (a horizon line that wobbles if pitch drifts)
   - 5-second countdown ring

   TASK 2 — DDK:
   - Show pa-ta-ka with rhythm dots underneath (5 cycles per second visualized)
   - Real-time syllable detection visualization
   - Encouragement copy: "Faster is better than louder"

   TASK 3 — READING:
   - Thai paragraph in Fraunces, well-spaced
   - Highlight current sentence (eye-guided)
   - Pause/resume allowed
   - Word-level karaoke-style highlight using Web Speech API forced alignment if available

   POST-CAPTURE:
   - Each task has a "Listen back" button before submitting
   - User can re-do any task
   - Final submit uploads 3 files

2. Audio capture details:
   - Format: WAV 16kHz mono (downsample on client via Web Audio API)
   - Bitrate: 16-bit PCM
   - Max length per file: configurable (5s / 10s / 60s)
   - Use AudioWorklet for low-latency capture
   - Apply gentle high-pass filter (80Hz) to remove DC offset



4. ML pipeline (server-side):
   - Acoustic features: jitter, shimmer, HNR, MFCC (13 coeffs + Δ + ΔΔ), formants F1-F4
   - DDK features: syllable rate, rate variability, voice onset time
   - Sustained: pitch (F0) mean & std, intensity decay
   - Reading: prosody features, articulation rate
   - Model: ensemble of (a) XGBoost on hand-crafted features, (b) wav2vec2-base fine-tuned classifier
   - Output: probability + confidence + per-feature contribution

UX INNOVATIONS:
- Calibration is GAMIFIED: a "warm up your voice" 3-step mini-game (hum, oh, ah) before real tasks. Hides the calibration in a friendly wrapper.
- During sustained phonation, a teal "stream" flows from the mouth area on screen, swelling with volume — feedback that doesn't distract
- For DDK, after the take, show a "rhythm map" — dots laid out in time showing where each syllable landed. Beautiful AND informative.
- Recording UI has NO red dot (anxiety-inducing). Instead, a soft pulsing teal aura.
- Privacy reassurance: subtle copy below recorder: "Audio processed and discarded after analysis unless you opt in to research"

EDGE CASES:
- Bluetooth headset detection → warn (latency issues)
- AirPods / earphones → recommend remove, mic too close to ear
- Noisy environment → re-prompt with helpful tip ("try a quieter room")
- Multiple-mic devices → let user select
- iOS Safari quirks: need user gesture to start AudioContext; handle silently
```

---

## Prompt 5 — Test 3 — Handwriting + Spiral

```
TASK: Build handwriting + spiral drawing tests with kinematic capture.

CONTEXT: Two sub-tests:
A) HANDWRITING: User writes a fixed Thai sentence ("ฉันไปตลาดเช้านี้") or English sentence ("The quick brown fox jumps")
B) SPIRAL: User traces a printed Archimedes spiral guide

We capture x, y, timestamp, pressure (when available via PointerEvent), tilt (Apple Pencil), to extract velocity, acceleration, jerk, and tremor frequency in the trace.

DELIVERABLES:

1. Frontend /screening/handwriting and /screening/spiral

2. Canvas component <KinematicCanvas>:
   - Use PointerEvent (not TouchEvent) — gives pressure on stylus devices
   - Sampling rate target: 60Hz minimum, 120Hz if device supports
   - Capture: { x, y, t, pressure, tiltX, tiltY, pointerType }
   - Render with smooth Bézier interpolation, but STORE raw points
   - Stroke styling: ink-like, slight pressure-responsive width (1-3px)
   - Background: faint dot grid (4mm spacing simulating paper)

3. SPIRAL screen:
   - Show faint guide spiral (Archimedes, 4 turns, ~80mm diameter)
   - User starts from center, traces outward
   - Real-time progress indicator (how much of the spiral they've covered)
   - "Trace at a comfortable speed" — no time pressure
   - On completion: show user's trace overlaid on guide, with "good job" framing

4. HANDWRITING screen:
   - Show target sentence above a lined writing area
   - "Write naturally, no pressure to be neat"
   - One line at a time, can extend
   - Detect end via "Done" button + 3s idle auto-finish prompt

5. Upload:
   POST /screening/handwriting/:sessionId
   POST /screening/spiral/:sessionId
   Body: { points: [...], deviceInfo, screenDPI, completionTimeMs }

6. ML features (server):
   - Spiral: deviation from ideal (Hausdorff distance), variance of pen velocity, tremor frequency via FFT on radial deviation, number of pen lifts
   - Handwriting: average stroke velocity, micrographia indicator (size decrement), pressure variability (if available), pause durations
   - Model: CNN on rasterized image + LSTM on (x,y,t) sequence → concatenated logits → XGBoost meta-classifier

UX INNOVATIONS:
- THIS IS THE FLAGSHIP TEST — make it gorgeous.
- The spiral guide appears with an animated "drawing" itself first (3s sketch animation) — sets the tone
- After completion, the user's trace is shown with a "story" reveal: the trace replays at 4x speed, leaving a teal ink trail. Then the analysis overlay fades in showing velocity zones (color-coded but in muted teal/sage, never red-alarm).
- For handwriting, the target sentence is in Fraunces, large, beautifully spaced. The writing area has subtle "guideline" but feels like a real journal page.
- Stylus-aware: if Apple Pencil detected, show "Apple Pencil detected — best capture mode" badge
- Mid-stroke: subtle haptic feedback (Vibration API) on every 5th sample if device supports — provides physical feedback that elderly users find reassuring
- Compare your spiral to "yours from before" if returning user — longitudinal motif

ACCESSIBILITY:
- Allow voice navigation between tasks
- Provide audio description of the spiral guide
- For users without touch device: webcam-based pen tracking (Phase 2) — for now, gracefully tell them this test requires touch/stylus
```

---

## Prompt 6 — Test 4 — Finger tap

```
TASK: Build alternating finger tap test for bradykinesia detection.

CONTEXT: The user taps two on-screen targets alternately as fast and as accurately as possible for 30 seconds. PD signature is "sequence effect" — taps slow down or amplitude decreases over time.

DELIVERABLES:

1. Frontend /screening/finger-tap

2. Two large circular targets:
   - 80px diameter, 200px apart horizontally
   - Centered vertically on screen
   - One labeled "L" (left), one "R" (right)
   - Soft teal when idle, brighter teal on tap, with ripple animation
   - Display tap counter centered between targets

3. Flow:
   - Demo screen: animated finger demonstrates the motion (Lottie or CSS)
   - "Practice round" — 5 taps, no timer
   - "Real round" — 30 seconds, big countdown
   - Optional: "Now with the other hand" (dominance handled gracefully)

4. Capture (use PointerEvent / TouchEvent):
   - Every tap: { target: 'L'|'R', t, x, y, force (if available), correct_target: bool }
   - Use Performance.now() for sub-ms timing
   - Audio click feedback (subtle, can be muted)
   - Visual feedback: ripple on the tapped target

5. Upload:
   POST /screening/fingertap/:sessionId
   Body: { taps: [...], handedness, totalDurationMs, sampleRate }

6. ML features (server):
   - Inter-tap interval (ITI): mean, std, CV
   - Sequence effect: linear regression slope of ITI over time (positive = slowing)
   - Amplitude decrement: tap position consistency over time
   - Accuracy: % taps on correct target
   - Rhythm: FFT of ITI sequence
   - Model: 1D-CNN on time-series of ITIs + handcrafted features ensemble

UX INNOVATIONS:
- During the test, the BACKGROUND subtly shifts color as time progresses — calm cyan to warm sage. Provides time awareness without an obtrusive countdown.
- The tap counter doesn't just count up — it has a "rhythm visualizer": dots appearing in a circle around the counter, one per tap. Shows rhythm at a glance.
- If the user is significantly slowing, the encouragement copy adapts: "you're doing great — keep your pace if you can" (not "go faster")
- Post-test: show a beautiful rhythm visualization — taps plotted as dots on a horizontal timeline, with color showing left/right. User sees their own rhythm.
- "Other hand" prompt is OPTIONAL not mandatory — many elderly users have asymmetric capability

ANTI-CHEAT / VALIDITY:
- Detect "rapid tap on same target" (cheating or misunderstanding) — re-explain
- Detect "no taps at all" — kindly check if they want a different test
- Detect device orientation changes mid-test — flag for review
```

---

## Prompt 7 — Test 5 — Tremor analysis

```
TASK: Build tremor analysis using smartphone IMU sensors.

CONTEXT: Resting tremor (4-6 Hz) is the most distinctive PD sign. We use DeviceMotion API to capture accelerometer + gyroscope while the user holds the phone in different postures.

PROTOCOLS (3 sub-tests):
1. RESTING: Phone in lap, hand relaxed on top, 15s
2. POSTURAL: Arm extended forward, phone held, 15s
3. KINETIC: Move phone from chest to forward-extended position 5 times

DELIVERABLES:

1. Frontend /screening/tremor

2. Pre-test:
   - iOS permission request modal (requestPermission for DeviceMotionEvent)
   - Fallback message for unsupported devices (most desktops)
   - Visual "how to hold" illustration for each posture
   - Calibration: hold still 3s to record baseline noise

3. During capture:
   - Real-time waveform of accelerometer magnitude
   - 3D-rendered phone illustration showing target posture
   - Live "stability indicator" — a pulsing glass orb that distorts with motion
   - Countdown timer with breath-rhythm pulse

4. Capture details:
   - DeviceMotionEvent at full rate (60Hz on most devices)
   - Capture: { acceleration: {x,y,z}, accelerationIncludingGravity, rotationRate: {alpha,beta,gamma}, interval, t }
   - Persist to IndexedDB during capture (in case of tab background)
   - Compress to TypedArrays for efficient upload

5. Upload:
   POST /screening/tremor/:sessionId
   Body: { protocol: 'resting'|'postural'|'kinetic', samples: [...], deviceInfo }

6. ML pipeline:
   - Bandpass filter 1-15Hz
   - FFT on 8s sliding windows
   - Peak detection in 4-6Hz (resting) and 6-12Hz (action) bands
   - 1D-CNN on raw windowed signal (96-sample windows at 32Hz)
   - Output: tremor present (y/n), peak frequency, amplitude, side dominance estimate

UX INNOVATIONS:
- The 3D phone illustration uses real-time IMU data to ROTATE in sync with the user's actual phone position. Live mirror. Hugely engaging.
- "Stability orb" visualization is mesmerizing — calm when still, distorted when shaking. Users instinctively try to make it calm, which is exactly what we want them to attempt.
- Audio feedback option: a low hum that gets louder with motion. Helps visually-impaired users.
- After the test, show a tremor "constellation": each FFT peak plotted as a star in the night sky. Beautiful + informative.
- Compare to age-matched baseline: "Your stability is similar to most people in your age group" — non-alarming framing
- Caregiver mode: caregiver holds the phone while patient places their hand on top — clear instructions

EDGE CASES:
- Desktop user → graceful "this test needs a smartphone" with QR to continue on mobile
- iOS Safari permission denied → guide to settings with screenshot
- User puts phone down (no motion at all) → detect and re-prompt
- Phone in case affecting sensor → mention in pre-test
```

---

## Prompt 8 — Test 6 — Gait analysis

```
TASK: Build gait analysis with TWO capture modes — user picks based on capability.

MODE A — POCKET MODE: Phone in front pocket, walk 20 meters straight
MODE B — VIDEO MODE: Set phone on table 3m away, walk back and forth across camera

DELIVERABLES:

1. Frontend /screening/gait with mode-picker

2. POCKET MODE:
   - Pre-walk: "place phone in your front pocket, screen facing your body"
   - "Find a 20-meter clear straight path"
   - Voice-guided countdown: "Start walking... walk normally..."
   - After detection of motion stopping for 3s, auto-finalize
   - Capture: IMU at 60Hz, GPS for distance estimation
   - Features: cadence, step length symmetry, double-support time, swing variance

3. VIDEO MODE:
   - Use MediaPipe Pose via @mediapipe/tasks-vision (browser-native)
   - Camera setup: prop phone on table, instructions to leave 3m clearance
   - Walk back and forth 3 times
   - Real-time skeleton overlay (subtle, teal lines)
   - Extract 33 keypoints per frame at 30fps
   - Features: arm swing amplitude/symmetry, step length, posture lean, freezing detection

4. Upload:
   POST /screening/gait/:sessionId
   Body: { mode: 'pocket'|'video', samples: [...], features: {...} }
   For video mode, upload extracted keypoints (NOT video) — privacy first

5. ML pipeline:
   - Step detection via peak finding on vertical accel
   - Cadence (steps/min), step time variability (CV)
   - Asymmetry index between left/right
   - For video: temporal CNN on keypoint sequences
   - Freezing of gait detection: high-freq trembling component (3-8Hz) in vertical accel during walking

UX INNOVATIONS:
- Mode picker: shows two beautiful illustrations + estimated accuracy + space required. User makes informed choice.
- POCKET MODE has a "GPS-free" backup: uses step-counted distance from IMU integration
- VIDEO MODE shows real-time pose overlay in a glass-bordered preview — only YOUR keypoints, no video stored
- Walk timer is voice-narrated by default ("good pace... half way there...") — natural language not robotic
- Privacy guarantee front-and-center: "No video leaves your device. Only motion patterns."
- Post-test: animated gait visualization — abstract footprints showing cadence, symmetry, with poetic phrasing of the data

ACCESSIBILITY:
- Skip gait test if mobility impaired — first-class option
- Allow caregiver to help position phone
- Provide audio narration of all instructions

EDGE CASES:
- Pocket mode with insufficient walking distance → require minimum threshold
- Video mode in low light → check brightness, suggest more light
- Camera permission denied → fallback to pocket mode prompt
- User walks toward camera not across → re-prompt with diagram
```

---

## Prompt 9 — Results screen

```
TASK: Build the multi-modal fusion result screen — the most important UX moment.

CONTEXT: After all tests (or whichever subset completed), the user sees their result. This screen must be CALM, INFORMATIVE, NEVER ALARMING, and actionable.

DELIVERABLES:

1. Frontend /screening/result/:sessionId

2. SCREEN STRUCTURE (vertical scroll):

   HERO — "Your screening summary"
   - Big serif heading (Fraunces) with the qualitative band (NOT a number)
   - Visual: a custom radial chart showing the 6 modalities as petals
   - Petal length = signal strength, color = within-normal / elevated
   - Center shows overall band ("Low concern" / "Some signs" / "Several signs — see a doctor")

   "WHAT WE FOUND" — per-test breakdown
   - Each test as a glass card with:
     - Test name + icon
     - Qualitative finding ("Voice patterns within typical range")
     - "Tap to learn more" → expands with simple explanation + a chart
   - Per-test charts in muted teals/sages, never alarm colors

   "WHAT THIS MEANS"
   - Plain-language explanation in TH/EN
   - Critical disclaimer (TOR requirement) — but elegantly framed, not buried:
     "This is a screening tool, not a diagnosis. We strongly recommend discussing these results with a healthcare professional."

   "NEXT STEPS" — action cards
   - "Find a neurologist near me" → map view (Google Places API)
   - "Share with my doctor" → PDF report with QR code
   - "Talk to my family" → simplified family summary
   - "Save my progress" → set re-test reminder in 6 months

   "YOUR PROGRESS" (if returning user)
   - Longitudinal chart of past sessions
   - Each session as a node on a timeline, current highlighted

3. Backend:
   GET /screening/results/:sessionId
   - Combines all test outputs
   - Runs late-fusion model (server-side)
   - Returns: { overall_band, per_test_findings, confidence_interval, top_signals, recommended_actions }

4. PDF Report (downloadable):
   - Header: NeuraScreen + ChulaMed Faculty logos + session ID + date
   - All findings in professional medical-letter style
   - Charts embedded as SVG
   - Doctor-friendly: includes raw scores, confidence intervals, methodology footer
   - QR code at top — links to doctor portal where they can see raw signals
   - Generated server-side with Puppeteer or similar

UX INNOVATIONS:
- NO red colors, NO alarming icons (no warning triangles, no exclamation marks)
- Risk language is dignified:
  - "Low concern" — not "negative"
  - "Some signs present" — not "moderate risk"
  - "Several signs — consider seeing a doctor" — not "high risk / positive"
- Confidence is communicated visually with a soft probability ribbon, not a percentage
- The radial chart with petals is hand-illustrated feeling — uses bezier curves with intentional imperfection
- A "read this to me" button reads the whole result aloud in TH/EN
- A "share with family" mode strips medical jargon and produces a parent-to-child-readable summary
- Encouragement is woven throughout: "Thank you for taking the time to care for your health"

CRITICAL COPYWRITING (TOR + ethics):
- Never say "you have Parkinson's"
- Never say "negative" or "positive" — frame as concerns and signs
- Always end with "see a doctor" affordance
- Make the "save for later" feel meaningful, not anxiety-inducing

ANALYTICS:
- Track which next-step actions are most-clicked
- Track if users come back for re-screening (key efficacy metric)
- Anonymized only — never PII in events
```

---

## Prompt 10 — Dashboard

```
TASK: Build the medical staff dashboard for PD Center of Excellence (TOR Section 2).

CONTEXT: For Data Viewer / Data Analyst / Admin roles. Must visualize 200,000+ records efficiently.

DELIVERABLES:

1. Layout:
   - Left sidebar: navigation (Overview / Records / Cohorts / Settings)
   - Top bar: org switcher, search, alerts, user menu
   - Main area: dashboard widgets in responsive grid

2. OVERVIEW page:
   - 4 hero KPI cards: Total screenings, This month, Active users, High-risk referrals
   - Map of Thailand with heatmap of screening density (use Leaflet + GeoJSON of provinces)
   - Time-series chart: screenings per day with anomaly markers
   - Risk distribution pie/donut (low/moderate/elevated)
   - Demographic breakdown: age × sex × province filters

3. RECORDS page:
   - Searchable, sortable, filterable table of all sessions
   - Filters: date range, sex, age band, province, risk band, test types completed
   - Per-row: ID (anonymized), date, demographics, risk band, completion status
   - Row click → drawer with full session detail (raw signals, ML output, per-test breakdown)
   - Bulk export to CSV/Excel (with permission check + audit log entry)

4. COHORTS page:
   - Build cohorts via filter rules
   - Save and name cohorts
   - Compare cohorts: side-by-side risk distributions, demographic breakdowns
   - Useful for research analyst role (TOR mentions "Data Analyst สามารถดู Dashboard ดูข้อมูลการคัดกรอง รวมถึงสามารถแสดงความเห็น และจัดกลุ่มข้อมูลของการคัดกรองได้")

5. ADMIN page:
   - User management (add/edit/remove staff)
   - Consent management overview
   - Audit log viewer (filterable, exportable)
   - Data deletion requests queue


UX INNOVATIONS:
- "Command Bar" (cmd+k) for quick search across records, cohorts, settings — feels Linear-like in a medical context
- Time-series chart supports brush-to-zoom and annotation (analysts can add notes to anomalies)
- Map uses tile-server-free SVG of Thailand provinces, animated drill-down
- Cohort builder is a visual rule chain (like Notion filter blocks), not a JSON editor
- Dark mode for late-night research sessions — high-contrast medical-friendly palette
- All charts use the same color language as the public app — continuity
- Export action shows a "preview" of what will be exported before confirming — prevents accidental PII leaks

PERFORMANCE:
- Records table: TanStack Virtual for windowed rendering
- Charts: defer render until in viewport
- ClickHouse for aggregation queries if PostgreSQL hits limits
- Server-side filter/sort, never load full dataset client-side

SECURITY:
- All admin actions require fresh auth (re-prompt password if >15min)
- Every PII view logged
- Export creates audit trail with exporter + reason field
- Role-based view filtering (Data Viewer cannot see PII, only aggregates)
```

---

## Prompt 11 — AI/ML service

```
TASK: Build the FastAPI ML inference service (TOR Section 3).

DELIVERABLES:

1. FastAPI service `apps/api-ai`:
   POST /predict/questionnaire
   POST /predict/voice
   POST /predict/handwriting
   POST /predict/spiral
   POST /predict/fingertap
   POST /predict/tremor
   POST /predict/gait
   POST /predict/fusion         (combines all available signals)
   GET  /models/versions
   GET  /health

2. Each predict endpoint:
   - Receives processed signal or raw upload reference
   - Loads versioned model from MLflow registry
   - Returns: {
       prediction: { label, probability },
       confidence: { ci_lower, ci_upper, method },
       explainability: { top_features: [...], shap_values: {...} },
       model_version: 'v1.2.3',
       inference_time_ms: 42
     }

3. Model training pipelines (separate, in `ml/training/`):
   - Each test has its own training script
   - Reproducible with seed
   - Logged to MLflow with: hyperparams, metrics (AUC, F1, sensitivity, specificity, NPV/PPV), confusion matrix, feature importance
   - Cross-validation 5-fold stratified
   - Calibration via Platt scaling

4. Datasets to source/recommend:
   - Voice: mPower study, ItalianPVS, Sakar UCI Parkinson voice
   - Spiral/Handwriting: HandPD, NewHandPD, PaHaW
   - Tremor: PhysioNet daily-living, custom collection
   - Gait: PhysioNet gpdb, Daphnet FoG
   - Questionnaire: NMSQuest validation studies (you'll need partnership with Chulalongkorn for Thai data)

5. Fusion model:
   - Late fusion via stacked ensemble (logistic meta-learner)
   - Handles missing modalities gracefully (only available signals used)
   - Outputs calibrated probability + uncertainty (using ensemble variance)

6. Explainability:
   - SHAP for tabular models (questionnaire, fusion)
   - Grad-CAM for image models (spiral)
   - Attention weights for transformer models (voice wav2vec2)
   - Saliency maps for time-series (tremor, tap, gait)

7. API gateway / integration (TOR 3.6):
   - REST API with versioning (/v1/predict/...)
   - OpenAPI spec auto-generated
   - Webhook support for async heavy jobs
   - Rate limiting per API key
   - Audit log of every prediction (input hash, output, ts) for traceability

8. MLOps:
   - GitHub Actions for model retraining triggers
   - Drift detection: monitor input distribution vs training distribution
   - Shadow mode: new models score in parallel before promotion
   - A/B testing capability for model versions

CRITICAL CONSIDERATIONS:
- All models must report calibrated probabilities, not raw logits
- No black-box decisions — every prediction must have explainability output
- Bias auditing: report performance across age, sex, language strata
- Document the Thai-specific tuning (voice models especially)
- This is for clinical research, not direct diagnosis — copy disclaimers everywhere
```

---

## Prompt 12 — LINE LIFF

```
TASK: Build LINE LIFF integration (TOR requirement 1.4 — Rich Menu access via LINE Web Browser).

DELIVERABLES:

1. LIFF App registered with appropriate scope (profile + openid)

2. Frontend changes:
   - Detect LIFF context via `liff.isInClient()`
   - When in LINE, hide redundant headers (LINE has its own)
   - Use LINE profile (displayName, pictureUrl) for friendlier UX
   - Adjust viewport: LINE in-app browser has unique chrome

3. Auth flow:
   - On LIFF init, call POST /auth/login/line with idToken
   - Backend verifies idToken with LINE's public keys
   - Returns app JWT — proceed as normal user

4. Rich Menu setup (TOR 1.4):
   - Design a Rich Menu with 6 buttons:
     - เริ่มคัดกรอง / Start screening
     - ผลล่าสุดของฉัน / My latest result
     - ทดสอบใหม่ / New session
     - หาแพทย์ใกล้ฉัน / Find a doctor
     - แชร์ให้ครอบครัว / Share with family
     - ตั้งค่า / Settings
   - Each opens the corresponding LIFF URL

5. Notifications:
   - LINE Notify integration for results delivery (with consent)
   - "Test reminder" feature: schedule re-screening reminder via LINE message
   - Caregiver invite: send LIFF link to caregiver via LINE

6. Sharing:
   - Use liff.shareTargetPicker() for sharing results
   - Share to family member, caregiver, or doctor
   - Shared message includes only what user opts to share (granular)

UX CONSIDERATIONS:
- Many Thai elderly users are MORE comfortable in LINE than browsers — make LIFF mode feel native
- Use LINE's standard UI patterns where appropriate (bottom nav)
- Keep brand consistent with web app
- Handle LINE-specific edge cases: in-app browser limitations, no service worker, limited storage

TESTING:
- LIFF Inspector for debugging
- Test on actual LINE app (iOS + Android), not just LIFF playground
- Test the Rich Menu deep links thoroughly
```

---

## 📋 Order of building (recommended)

Sprint 1 (Foundation — 2 weeks):
- Prompt 1 (Design system + landing)
- Prompt 2 (Auth + consent)
- Prompt 3 (Questionnaire — easiest to validate end-to-end)

Sprint 2 (Core tests — 3 weeks):
- Prompt 4 (Voice)
- Prompt 5 (Handwriting/Spiral) — flagship UX
- Prompt 6 (Finger tap)

Sprint 3 (Sensor tests — 3 weeks):
- Prompt 7 (Tremor)
- Prompt 8 (Gait)
- Prompt 9 (Results)

Sprint 4 (Backend depth — 2 weeks):
- Prompt 10 (Dashboard)
- Prompt 11 (AI service)
- Prompt 12 (LINE LIFF)

Sprint 5 (Polish + UAT + Docs — 2 weeks):
- TOR-compliance audit document
- Training materials
- Performance optimization
- Penetration test fixes

Total: 12 weeks (90 days = TOR requirement ✅)
