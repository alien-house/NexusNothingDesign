# NEXUS STRATEGY — Design Tokens v2

## 1. TYPOGRAPHY

### Font Stack

| Role | Font | Weight | Use |
|------|------|--------|-----|
| **見出し（日本語）** | `"Noto Serif JP"` | 400, 700 | ページタイトル・セクション見出し |
| **本文（日本語）** | `"Noto Sans JP"` | 400, 500 | 本文・ラベル・説明文 |
| **英字・数値** | `"Inter"` | 300, 400, 600, 700 | 英字見出し・数値・タグ |

```html
<link href="https://fonts.googleapis.com/css2?family=Noto+Sans+JP:wght@400;500;700&family=Inter:wght@300;400;600;700&display=swap" rel="stylesheet">
```

**なぜこの組み合わせか:**
- Noto Sans JP: 読みやすく信頼感のある日本語。見出しも本文もこれ一本でまとめる。
- Inter: 数値・英字ラベル・ナビに現代的な精度感を与える。
- Noto Serif JPは使わない。親しみやすさと現代感を優先。

### Type Scale

| Token | Size | Weight | Line Height | Use |
|-------|------|--------|-------------|-----|
| `--t-hero` | 56px | 700 | 1.2 | ヒーロー大見出し |
| `--t-h1` | 40px | 700 | 1.3 | ページタイトル |
| `--t-h2` | 32px | 700 | 1.35 | セクション見出し |
| `--t-h3` | 22px | 700 | 1.4 | カード見出し・小見出し |
| `--t-h4` | 18px | 500 | 1.5 | サブ見出し |
| `--t-body` | 16px | 400 | 1.85 | 本文（日本語は広めに） |
| `--t-small` | 14px | 400 | 1.7 | 補足・説明 |
| `--t-caption` | 12px | 400 | 1.5 | キャプション・注釈 |
| `--t-label` | 11px | 600 | 1.2 | ラベル・タグ・カテゴリ |

### 使用ルール
- 見出しは Noto Serif JP。「御社のDXを加速する」のような格のある表現に
- 本文・説明は Noto Sans JP。読みやすさ最優先
- 数値（94%、230社）は Inter Bold。数字だけフォントを変えて精度感を出す
- 英語タグ・カテゴリは Inter SemiBold、uppercase
- 文字サイズは1ページで最大5種類まで

---

## 2. COLOR SYSTEM

### コンセプト：爽やか・清潔・信頼
JAFTASの配色を参考に、「空と水を感じる明るい青」をベースとする。重くならず、軽すぎず。

### Base Colors（白背景が基本）

| Token | Hex | Role |
|-------|-----|------|
| `--white` | `#FFFFFF` | メイン背景 |
| `--bg-subtle` | `#F0F7FF` | セクション背景（ごく薄い青白） |
| `--bg-blue-light` | `#E1EFFD` | 青みのある薄いセクション背景 |
| `--surface` | `#FFFFFF` | カード・コンポーネント背景 |
| `--border-light` | `#E8F0F8` | 最も薄いボーダー |
| `--border` | `#C8DAF0` | 通常ボーダー |

### Text Colors

| Token | Hex | Role |
|-------|-----|------|
| `--text-heading` | `#0A2540` | 見出し（深い紺。白背景で格が出る） |
| `--text-body` | `#334E68` | 本文（やや青みがかったチャコール） |
| `--text-sub` | `#627D98` | サブテキスト・ラベル |
| `--text-muted` | `#9FB3C8` | 補足・無効テキスト |

### Blue Accent（JAFTASの爽やかな青系）

| Token | Hex | Role |
|-------|-----|------|
| `--blue-pale` | `#E8F4FD` | 青の最薄背景・タグ背景 |
| `--blue-light` | `#BAD8F7` | アイコン背景・区切り |
| `--blue-mid` | `#3EA8E5` | メインアクセント（空色・水色） |
| `--blue-main` | `#1A8FD1` | ボタン・リンク・強調 |
| `--blue-deep` | `#0D6FA8` | ホバー・濃い強調 |
| `--blue-navy` | `#0A4578` | ヘッダー・フッター・CTAブロック背景 |
| `--blue-dark` | `#062C50` | 最も深い紺（フッター背景） |

**青の使い方ルール:**
- `--blue-pale` / `--bg-subtle` → セクション背景の色分け
- `--blue-mid` → アイコン・グラフィックアクセント
- `--blue-main` → CTA ボタン、リンク、数値ハイライト
- `--blue-navy` → ヘッダー、フッター、CTAブロック背景
- グラデーションは `--blue-mid` → `--blue-navy` の方向のみ許可（JAFTASスタイル）

### Status Colors

| Token | Hex | Role |
|-------|-----|------|
| `--success` | `#059669` | 達成・完了 |
| `--warning` | `#D97706` | 注意 |
| `--error` | `#DC2626` | エラー |

---

## 3. SPACING

| Token | Value | Use |
|-------|-------|-----|
| `--s-2xs` | 4px | アイコン横の最小隙間 |
| `--s-xs` | 8px | コンポーネント内密着部分 |
| `--s-sm` | 16px | 要素間の標準余白 |
| `--s-md` | 24px | グループ間 |
| `--s-lg` | 40px | カード内パディング |
| `--s-xl` | 64px | セクション内余白 |
| `--s-2xl` | 96px | セクション間余白 |
| `--s-3xl` | 128px | ヒーロー余白 |

---

## 4. SHADOW & ELEVATION

白背景では影を積極的に使ってカードの存在感を出す。ただし濃くしすぎない。

```css
--shadow-xs:  0 1px 2px rgba(10,69,120,0.06);
--shadow-sm:  0 2px 8px rgba(10,69,120,0.08);
--shadow-md:  0 4px 16px rgba(10,69,120,0.10);
--shadow-lg:  0 8px 32px rgba(10,69,120,0.12);
--shadow-blue: 0 4px 20px rgba(26,143,209,0.25);
```

青みがかった影にすることで、白背景でも浮き上がりが自然に見える。

---

## 5. BORDER RADIUS

| Token | Value | Use |
|-------|-------|-----|
| `--r-xs` | 4px | タグ・バッジ（角ばった印象） |
| `--r-sm` | 6px | ボタン・インプット |
| `--r-md` | 10px | カード・コンポーネント |
| `--r-lg` | 16px | 大きなカード |
| `--r-xl` | 24px | ヒーローカード・モーダル |
| `--r-full` | 9999px | ピル型タグ |

---

## 6. GRADIENT（JAFTASスタイルの青グラデーション）

```css
/* ヘッダー・CTAブロック背景 */
--grad-hero: linear-gradient(135deg, #0A4578 0%, #1A8FD1 100%);

/* セクション背景（薄い） */
--grad-subtle: linear-gradient(180deg, #F0F7FF 0%, #FFFFFF 100%);

/* カードアクセント */
--grad-card: linear-gradient(135deg, #3EA8E5 0%, #0D6FA8 100%);
```

グラデーションはヘッダー・フッター・CTAブロック・ヒーロー背景のみ使用可。
カード本体・本文エリアには使わない。

---

## 7. MOTION

- Duration: 180ms micro、280ms transitions
- Easing: `cubic-bezier(0.4, 0, 0.2, 1)`（Material Design標準。自然で滑らか）
- カードホバー: `translateY(-4px)` + `shadow-md` → `shadow-lg`
- ボタンホバー: `background` 色変化のみ。スケール禁止。

---

## 8. LAYOUT

- Max width: 1180px、margin auto
- Gutter: 28px（desktop）、16px（mobile）
- Section padding: 88px top/bottom（desktop）、56px（mobile）
- Page side padding: 48px（desktop）、24px（tablet）、16px（mobile）
