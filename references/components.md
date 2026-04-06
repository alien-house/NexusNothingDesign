# NEXUS STRATEGY — Components

## 1. CARDS / SURFACES

- Background: `--surface` or `--surface-raised`
- Border: `1px solid --border-visible`, or none
- Radius: 12–16px standard cards, 8px compact, 4px technical/data
- Padding: 24–32px standard, 16px compact
- No shadows. Flat surfaces, border separation only.

---

## 2. BUTTONS

| Variant | Background | Border | Text | Radius |
|---------|-----------|--------|------|--------|
| Primary | `--text-display` | none | `--black` | 4px (technical) |
| Secondary | transparent | `1px solid --border-visible` | `--text-primary` | 4px |
| Ghost | transparent | none | `--text-secondary` | 0 |
| Destructive | transparent | `1px solid --accent` | `--accent` | 4px |

All buttons: Space Mono, 12px, ALL CAPS, letter-spacing 0.08em, padding 12px 24px. Min height 44px.

**Note:** Buttons use 4px radius (technical), NOT pill shape. NEXUS is more angular than Nothing — reflects engineering precision over consumer product warmth.

---

## 3. INPUTS

- Full border preferred: `1px solid --border-visible`, 4px radius
- Label above: Space Mono, ALL CAPS, `--text-secondary`, `--label` size
- Focus: border → `--text-primary`
- Error: border → `--accent`, message below in `--accent`
- Input text: Noto Sans JP for Japanese, Space Mono for data/codes

---

## 4. NAVIGATION

- Desktop: horizontal, left-aligned logo + right-aligned links
- Links: Space Mono, ALL CAPS, 12px, `--text-secondary`
- Active: `--text-display` + bottom `2px solid --text-display`
- Mobile: full-screen overlay, items stacked with large spacing
- CTA button in nav: Primary button style, rightmost

**Bracket style for section nav:**
```
[ STRATEGY ]  IMPLEMENTATION  TRAINING
```

---

## 5. DATA ROWS / STAT TABLES

- Dividers: `1px solid --border`, full-width. Row padding: 14–16px vertical
- Left: label (Space Mono, ALL CAPS, `--text-secondary`)
- Right: value (Space Mono, `--text-display`)
- Unit: adjacent to value, `--label` size, `--text-secondary`
- Trend: arrow inherits value's status color
- Never alternating row backgrounds. Dividers only.

**Company info table pattern:**
```
設立          2016年
従業員数      87名
拠点          東京・大阪・福岡
支援企業      230社
```

---

## 6. METRIC / KPI CARDS

The hero data display. Used on TOP page and CASES.

```
[ LABEL — Space Mono, ALL CAPS, --text-secondary ]

  94%           ← Space Mono, --display-xl, --text-display
  プロジェクト  ← Noto Sans JP, --body-sm, --text-secondary
  成功率
```

- Left-aligned, never centered
- One metric per card — never stack two primary numbers
- Always pair with descriptor below in Japanese
- Unit/suffix: `--label` size, adjacent, `--text-secondary`

---

## 7. SEGMENTED PROGRESS BARS

For case study outcomes, project progress, achievement rates.

**Anatomy:** Label + value above, full-width bar of discrete rectangular segments (2px gaps) below.

**Segments:** Square ends, no border-radius. Filled = solid status color. Empty = `--border`.

| State | Fill | When |
|-------|------|------|
| Neutral | `--text-display` | Normal progress |
| Success | `--success` | Goal achieved |
| Warning | `--warning` | At risk |
| Critical | `--accent` | Over limit / urgent |

Sizes: Hero 14–18px, Standard 8–10px, Compact 4–6px height.
Always pair with numeric readout. Bar = proportion, number = precision.

---

## 8. CASE STUDY CARDS

Extracted from FREEDOM X's grid layout, adapted to monochrome system.

```
┌─────────────────────────────┐
│ [INDUSTRY TAG]  [OUTCOME]   │
│                             │
│  94%                        │  ← Hero metric, Space Mono display
│  コスト削減率               │
│                             │
│  株式会社〇〇               │  ← Client (can be anonymized)
│  ─────────────────          │
│  課題: 〇〇〇〇〇〇         │
│  解決: 〇〇〇〇〇〇         │
└─────────────────────────────┘
```

- Grid: 3 columns desktop, 2 tablet, 1 mobile
- Hover: border brightens to `--border-visible`, no lift/shadow
- Active indicator: left `2px solid --accent`

---

## 9. PROCESS / STEP DISPLAY

Extracted from JAFTAS's step format, redesigned without illustrations.

```
STEP 01          STEP 02          STEP 03
────────         ────────         ────────
現状分析         戦略立案         実装支援
〇〇〇〇〇       〇〇〇〇〇       〇〇〇〇〇
〇〇〇〇         〇〇〇〇         〇〇〇〇
```

- Step numbers: Space Mono, `--label` size, `--text-secondary`
- Step title: Space Grotesk, `--heading` size, `--text-display`
- Connected by thin horizontal rule, not arrows or icons
- 3 columns desktop, stacked mobile

---

## 10. 2-COLUMN CTA

Extracted from FREEDOM X's contact footer pattern.

```
┌──────────────────┬──────────────────┐
│  お問い合わせ    │  資料請求        │
│                  │                  │
│  〇〇〇〇〇〇   │  〇〇〇〇〇〇   │
│                  │                  │
│  [ CONTACT → ]  │  [ DOWNLOAD → ] │
└──────────────────┴──────────────────┘
```

- Equal width columns, `1px solid --border-visible` divider
- Background: `--surface` on dark, `--surface` on light
- Button: Primary style left, Secondary style right

---

## 11. CLIENT LOGO STRIP

Trust signal. Monochrome treatment.

- All logos: `--text-secondary` opacity (filter: grayscale + opacity 0.5)
- Hover: full `--text-primary` opacity
- Layout: horizontal scroll on mobile, grid on desktop
- Label above: Space Mono, ALL CAPS — `TRUSTED BY`

---

## 12. TAGS / CATEGORY LABELS

- Border: `1px solid --border-visible`, no fill
- Text: Space Mono, `--caption`, ALL CAPS
- Radius: 4px (technical, not pill)
- Padding: 3px 8px
- Active: `--text-display` border + text

---

## 13. OVERLAYS & MODALS

No shadows. Layering through background contrast.

- **Modals:** Backdrop `rgba(0,0,0,0.85)`, dialog `--surface` + `1px solid --border-visible` + 8px radius, max 480px. Close: `[ × ]` top-right ghost.
- **Dropdowns:** `--surface-raised`, `1px solid --border-visible`, 4px radius, 44px items. Selected: left `2px --accent`. No shadow.
- **Toasts:** None. Use inline: `[SAVED]`, `[ERROR: 〇〇]`. Space Mono, near trigger element.

---

## 14. STATE PATTERNS

- **Error:** Border → `--accent` + Space Mono message below. Never red backgrounds.
- **Empty:** Center-padded (96px+). Headline `--text-secondary`, 1-line description `--text-disabled`. Optional dot-grid background. No illustrations.
- **Loading:** `[LOADING...]` in Space Mono, or segmented bar with percentage. No skeletons.
- **Disabled:** Opacity 0.35. Borders fade to `--border`.
- **Success inline:** `[完了]` or `[COMPLETE]` in `--success` color, Space Mono.

---

## 15. SECTION HEADER PATTERN

Extracted from 三崎組's dot-prefix headings, adapted.

```
· SERVICES                    ← Space Mono, --label, --text-secondary, ALL CAPS
DX戦略から実装まで、           ← Space Grotesk or Noto Sans JP, --display-md
一気通貫で支援します。
```

- The dot `·` is a middle dot (U+00B7), Space Mono, `--text-secondary`
- English section label always precedes Japanese headline
- Never centered — always left-aligned
