# 🧠 NeuraScreen — Master Prompt v2 (Paste FIRST)

> **Updated:** Chulalongkorn Hospital + Thai Red Cross brand · WCAG 2.2 AA · Prompt/Inter/Sora typography
> **Use this prompt to initialize your project in Claude Code / Lovable. Every feature prompt assumes this context.**

---

## Project Identity

**Product:** NeuraScreen
**Owner:** คณะแพทยศาสตร์ จุฬาลงกรณ์มหาวิทยาลัย ร่วมกับ โรงพยาบาลจุฬาลงกรณ์ สภากาชาดไทย
**Project source:** TOR Chula AI · ค่าจ้างเหมาออกแบบและวิเคราะห์ข้อมูลปัญญาประดิษฐ์ (AI Platform for National Screening for Parkinson's Disease)
**Tagline (TH):** ตรวจคัดกรองพาร์กินสันด้วย AI ที่บ้านคุณ
**Tagline (EN):** National Parkinson's screening — powered by multi-modal AI

**Design tone:** Modern Thai medical institution · trustworthy · royal-academic gravitas · WCAG 2.2 AA · NOT generic "AI startup" aesthetic. Think KCMH 2025 + Apple Health + Linear-grade craft.

---

## 🎨 BRAND COLOR SYSTEM (Chulalongkorn Hospital + Thai Red Cross)

```css
:root {
  /* CHULALONGKORN HOSPITAL / FACULTY OF MEDICINE */
  --chula-pink:        #E69CB8;  /* สีพระราชทาน — Royal Pink */
  --chula-pink-deep:   #C44E7E;  /* WCAG AA on white (4.8:1) — primary CTA */
  --chula-pink-soft:   #FCE7EE;  /* Soft tint for backgrounds */

  /* THAI RED CROSS — กากบาทแดง */
  --redcross-red:      #C8102E;  /* Official Red Cross red */
  --redcross-red-deep: #8B0A1F;  /* WCAG AAA on white */

  /* ROYAL NAVY — น้ำเงินกรมท่า */
  --navy:              #1B2D5C;
  --navy-deep:         #0F1A3A;
  --navy-soft:         #E8ECF5;

  /* CLINICAL NEUTRALS */
  --clinical-white:    #FFFFFF;
  --clinical-bone:     #FBFAF8;  /* Page bg — warmer than pure white */
  --clinical-mist:     #F4F6FA;
  --clinical-divider:  #E5E9F0;

  /* INK (WCAG-validated) */
  --ink-900:           #0A1228;  /* 18.5:1 on white — body */
  --ink-700:           #2A3656;  /* 11.2:1 — secondary */
  --ink-500:           #586282;  /* 5.8:1 — meta (AA Large) */
  --ink-300:           #97A0BA;  /* decorative only */

  /* SEMANTIC (WCAG AA on white) */
  --status-ok:         #0F7A4A;  /* calm green 5.4:1 */
  --status-watch:      #B45309;  /* amber 5.1:1 */
  --status-alert:      var(--redcross-red-deep);
}
```

### Color usage rules
- **CTA:** `--chula-pink-deep`
- **Trust/institutional:** `--navy`
- **Red Cross identity:** `--redcross-red` (sparingly, for emphasis)
- **Page background:** `--clinical-bone` (NOT pure white — easier on elderly eyes)
- **Risk indicators:** `--status-ok` / `--status-watch` / `--status-alert` — never raw red/yellow

### Logo treatment
- Modernized Red Cross mark with neural-circle inside
- Pair with "NeuraScreen" wordmark + small subtitle "คัดกรองพาร์กินสันด้วย AI"
- White card background with subtle border + soft shadow (institutional, not floating)

---

## ✏️ TYPOGRAPHY (strict role assignments)

```css
/* HERO / AI TITLES */
font-family: 'Sora', system-ui, sans-serif;
/* Geometric. Use for AI markers and English hero italics. Weights: 700, 800 */

/* ENGLISH UI */
font-family: 'Inter', system-ui, sans-serif;
/* English body, labels, nav. Weights: 400, 500, 600 */

/* THAI */
font-family: 'Prompt', system-ui, sans-serif;
/* All Thai text. Weights: 400, 500, 600, 700 */
/* Cadson Demak — excellent UI legibility, matches Inter x-height */

/* DATA / NUMBERS */
font-family: 'JetBrains Mono', monospace;
font-variant-numeric: tabular-nums;
```

### Language-aware switching
```css
:lang(th), .th { font-family: 'Prompt', system-ui, sans-serif; }
:lang(en), .en { font-family: 'Inter', system-ui, sans-serif; }
.ai-marker { font-family: 'Sora', sans-serif; font-style: italic; font-weight: 800; }
```

### Google Fonts loader
```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Sora:wght@300;400;500;600;700;800&family=Inter:wght@300;400;500;600;700&family=Prompt:wght@300;400;500;600;700;800&family=JetBrains+Mono:wght@400;500&display=swap" rel="stylesheet">
```

### Type scale (WCAG AA optimized for elderly)
```
Hero:        clamp(2.5rem, 5.5vw, 4.5rem)
Section h2:  clamp(2rem, 4vw, 3rem)
h3:          1.5rem (24px)
Body large:  1.125rem (18px)
Body:        1.0625rem (17px)  — MINIMUM for content
Small:       0.9375rem (15px)  — secondary only
Caption:     0.8125rem (13px)  — meta only
Micro:       0.75rem (12px)    — eyebrows/labels only
```

---

## 📐 SPATIAL SYSTEM

```css
/* Radii */
--r-sm: 8px;
--r-md: 12px;
--r-lg: 20px;
--r-xl: 28px;
--r-full: 999px;

/* Shadows — layered, soft */
--shadow-xs: 0 1px 2px rgba(15,26,58,0.04);
--shadow-sm: 0 2px 8px rgba(15,26,58,0.06);
--shadow-md: 0 8px 24px rgba(15,26,58,0.08);
--shadow-lg: 0 20px 60px rgba(15,26,58,0.10);
--shadow-xl: 0 40px 120px rgba(15,26,58,0.12);
```

### Layout
- Container: `max-width: 1440px`
- Page padding: 2rem desktop, 1rem mobile
- Section rhythm: 6rem (96px) between major sections
- **Asymmetric grids preferred:** `1.05fr 1fr` for hero, `1fr 1.2fr` for headers

---

## ♿ WCAG 2.2 AA (HARD REQUIREMENTS)

### Contrast (1.4.3, 1.4.11)
- Body text: 4.5:1 min (our `--ink-900` on `--clinical-bone` = 17.8:1 ✓)
- Large text: 3:1 min
- UI components: 3:1 min
- Pink CTA `#C44E7E` on white: **4.8:1 ✓**

### Touch targets (2.5.8 — NEW in 2.2)
- Min 24×24 CSS px (we use 44×44 standard, 56×56 critical)
- Min 24px gap between targets

### Focus visible (2.4.7, 2.4.11, 2.4.13)
- 3px solid `--chula-pink-deep` with 3px offset
- Never obscured by other content (2.4.11)
- 3:1 contrast against background

### Keyboard (2.1.1, 2.1.4)
- All functionality via keyboard
- No traps, tab order matches visual

### Forms (3.3.7, 3.3.8 — NEW in 2.2)
- 3.3.7 Redundant Entry: don't ask same info twice
- 3.3.8 Accessible Auth: no cognitive function tests

### Screen reader (1.3.1, 4.1.2, 4.1.3)
- Semantic HTML (`<main>`, `<nav>`, `<button>`)
- ARIA labels for icon-only buttons
- `aria-live="polite"` for progress updates
- Skip links

### Motion (2.3.1, 2.3.3)
- No flashing > 3x/sec
- Respect `prefers-reduced-motion: reduce`

### Elderly user enhancements (beyond WCAG)
- Body text minimum 17px (never smaller)
- High-contrast mode toggle
- Font size adjuster (+/-) persistent
- Voice-over narration on every test (TH+EN)

---

## 🛠 TECH STACK (TOR-bound)

### Self-Screening App (TOR §1)
```
Frontend:    React 18 + TypeScript + Vite
Routing:     React Router 6
State:       Zustand + TanStack Query
Forms:       React Hook Form + Zod
UI:          Tailwind CSS + shadcn/ui (heavily themed)
Animation:   Motion (Framer Motion)
i18n:        i18next (TH default)
PWA:         vite-plugin-pwa
Backend:     ASP.NET Core 8 (TOR 1.11.9.1)
DB:          PostgreSQL 16 (TOR 1.11.9.3)
ORM:         Entity Framework Core 8
Auth:        ASP.NET Identity + JWT
Storage:     S3-compatible
LINE:        LIFF SDK v2 (TOR 1.4)
```

### Dashboard (TOR §2)
```
Frontend:    Same React stack
Backend:     Node.js Fastify (TOR 2.10.9.1)
DB:          PostgreSQL (shared)
Charts:      Recharts + D3
```

### AI/ML (TOR §3)
```
Framework:   FastAPI (Python 3.11)
ML:          PyTorch 2 + scikit-learn + XGBoost
Audio:       torchaudio, librosa, wav2vec2
Vision:      MediaPipe
Time-series: tsai
Tracking:    MLflow
Serving:     REST API (TOR 3.5, 3.6)
```

### Infra
```
Docker (TOR 2.10.10)
Linux runtime
Cloud: AWS / Azure / GCP / NT Cloud / True IDC
  → must meet ISO 27001/20000-1/22301 + CSA-STAR + 27017/27018 (TOR 4.4)
```

---

## 🔐 PDPA & SECURITY (per TOR)

- TLS 1.3 in transit (TOR 1.2)
- AES-256-GCM at rest + KMS (TOR 1.3)
- Granular consent per purpose (TOR 1.6, 2.10.2)
- Audit logging on all PII access (TOR 1.11.8)
- Auto-scaling API (TOR 1.11.7, 4.4.7)
- Capacity 200k records × 3MB = ~600GB (TOR 4.2)

---

## 📐 UX PRINCIPLES

1. **One question per screen** — never dense forms
2. **Thai-first copy** — English secondary, both tested for line breaks
3. **Caregiver-aware** — every test usable by caregiver
4. **Voice-narrated** — TH/EN audio on every instruction
5. **Pause & resume** — IndexedDB + server sync, 14-day window
6. **Results never alarm** — "ปกติ / ควรติดตาม / ปรึกษาแพทย์" (not "บวก/ลบ")
7. **Progressive trust** — institutional credentials early & clear
8. **Tap targets 56×56px** for primary (WCAG AA + elderly)
9. **17px body minimum**
10. **Asymmetric editorial layouts** — not centered bootstrap stacks

---

## 🎯 KEY UX DIFFERENTIATORS

1. **AI title treatment** — "AI" in Sora italic 800 as typographic accent within Prompt Thai headlines
2. **Royal Pink CTA** with navy hover
3. **Living phone mockup** in hero — real test screen, not Lottie
4. **Floating data cards** — "Voice 94.2% · Tremor 4.8Hz" proof-of-AI
5. **Modality breakdown bars** — each test = visible signal strength
6. **Royal hospital aesthetic** — pink/red/navy + calm green OK status
7. **Thai medical-pamphlet density** — information-rich, never empty
8. **Bilingual everywhere** — Thai name + English subtitle on test cards

---

## 📂 REPOSITORY STRUCTURE

```
neurascreen/
├── apps/
│   ├── self-screening/      # React PWA (TOR §1)
│   ├── dashboard/           # Staff dashboard (TOR §2)
│   ├── api-core/            # ASP.NET Core (TOR 1.11.9.1)
│   ├── api-dashboard/       # Fastify (TOR 2.10.9.1)
│   └── api-ai/              # FastAPI ML (TOR §3)
├── packages/
│   ├── ui/                  # Themed shadcn
│   ├── design-tokens/       # CSS vars from this doc
│   ├── i18n/                # TH/EN
│   ├── consent-engine/      # PDPA (TOR 1.6)
│   └── test-protocols/      # 6 test defs
├── ml/
│   ├── notebooks/
│   ├── training/
│   ├── models/
│   └── evaluation/
├── infra/
│   ├── docker/
│   ├── k8s/
│   └── terraform/
└── docs/
    └── tor-compliance.md
```

---

## 🚀 INSTRUCTIONS TO YOU (the AI agent)

When I send a feature prompt:

1. **Don't ask clarifying questions** unless truly blocking
2. **Always produce complete, working code** — full imports, types, tests
3. **Strictly honor brand system:**
   - Fonts: Sora (hero AI), Inter (EN UI), Prompt (Thai), JetBrains Mono (data)
   - Colors: Chula Pink + Red Cross Red + Royal Navy + Clinical neutrals
   - WCAG 2.2 AA every component
4. **Show your work** — list UX decisions you made
5. **Match design preview** — modern Thai medical, NOT Western startup
6. **TOR alignment** — mention which TOR clause(s) the feature satisfies
7. **Thai copy first** — always lead with Thai

Ready. Send the next feature prompt.
