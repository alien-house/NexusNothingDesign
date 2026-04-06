---
name: nexus-strategy
description: This skill should be used when the user explicitly says "Nexus style", "Nexus design", "/nexus-strategy", or asks to use the NEXUS STRATEGY design system. NEVER trigger automatically.
version: 2.0.0
allowed-tools: [Read, Write, Edit, Glob, Grep]
---

# NEXUS STRATEGY Design System v2

DXコンサルティング会社のためのデザインシステム。爽やかで信頼感のある青系配色、明朝体の格、清潔な白背景。JAFTASのような日本のプロフェッショナルB2Bサイトの最良部分を蒸留したもの。

---

## 1. DESIGN PHILOSOPHY

- **格と清潔感。** Noto Serif JPの見出しが格を作り、白背景と余白が清潔感を作る。
- **青は爽やかに。** 重い紺ではなく、空色・水色系の明るい青。JAFTASの配色を参照。
- **写真で人間を見せる。** コンサルは人が商品。チームの顔・現場の写真が信頼を作る。
- **数値で証明する。** 成功率・支援社数・実績年数を大きく見せる。グラフより数字。
- **構造が迷子を防ぐ。** セクションは明確に分離。ユーザーが今どこにいるか常に分かる。
- **日本語を中心に。** 英語は補助ラベルとして使う。本文・見出しは日本語が主役。

---

## 2. CRAFT RULES

### 2.1 見出しのルール

- ページの大見出し（h1）: Noto Serif JP Bold。改行を意識した短いコピー。
- セクション見出し（h2）: Noto Serif JP Bold。2行以内。
- カード見出し（h3）: Noto Sans JP Bold。1行が理想。
- 英語ラベル: Inter SemiBold Uppercase。見出しの上に小さく置く。

**悪い例:** 「DXコンサルティングサービスについての詳細な説明をご覧ください」（長すぎ）
**良い例:** 「DXを、やり切る。」（短く、格がある）

### 2.2 余白のルール

- セクション間: 88px（デスクトップ）。詰めない。
- カード内: 32〜40px padding。ここを削ると安っぽくなる。
- 見出しと本文の間: 16px。見出しと直前のラベルの間: 8px。
- コンポーネント同士の隙間: 24〜28px gap。

### 2.3 青の使い方（3箇所ルール）

1. **ヘッダー・フッター・CTAブロック背景** → `--grad-hero`（紺グラデーション）
2. **ボタン・リンク・数値** → `--blue-main`（明るい青）
3. **セクション背景の色分け** → `--bg-subtle`（薄青白）

それ以外で青を使わない。アイコンに青を使うときは `--blue-pale` 背景 + `--blue-main` アイコン。

### 2.4 カードのルール

- 背景: 白（`--white`）
- ボーダー: `1px solid var(--border-light)`
- 影: `--shadow-sm`（ホバー時 `--shadow-md`）
- 角丸: `--r-md`（10px）が基本、大カードは `--r-lg`（16px）
- ホバー: `translateY(-4px)` + 影を強める

### 2.5 写真の扱い

- 人物写真: 顔が見えるサイズで。小さく使わない。
- オフィス・現場写真: セクション背景に敷くときは `brightness(0.4)` + 青オーバーレイ
- 写真にグレースケールは使わない（Nothing designの要素なので排除）
- カード内写真の高さ: サービスカード 200px、事例カード 180px、チーム 280px

### 2.6 プロフェッショナル感を作る細部

- 行間: 日本語本文は `line-height: 1.85` 以上
- 文字間隔: 見出しは `letter-spacing: -0.02em`（詰める）、本文は `0.01em`（少し開ける）
- 数値は Inter Bold で別フォント。`94%` の `%` は小さめ（70%サイズ）で隣に置く
- ボタンは padding `14px 36px` 以上。小さいボタンは安っぽい
- セクションラベル（英語 uppercase）は `font-size: 11px`、`letter-spacing: 0.12em`、`color: --blue-main`

---

## 3. ANTI-PATTERNS

- 黒・ダークグレー背景を使わない（白背景が基本。例外はヘッダー・フッター・CTAのみ）
- Space Mono等の等幅フォントを使わない
- ALL CAPS を日本語に使わない
- 波形・抽象グラフィックの装飾は使わない（JAFTASの悪い部分なので排除）
- 青を4箇所以上で使わない
- カードに `border-radius > 16px` を使わない
- グレースケール写真にしない
- カードの影を濃くしすぎない
- フォントサイズを1ページで6種類以上使わない
- 中央揃えを多用しない（ヒーローとCTAのみ可）
- アイコンを多用しない（使うなら統一したライブラリで）

---

## 4. SITE STRUCTURE

### Pages
1. **TOP** — ヒーロー + 実績数値 + サービス概要 + 事例 + チーム + CTA
2. **ABOUT** — ミッション + 沿革 + チーム + オフィス
3. **SERVICES** — 3サービス詳細（各ページ：課題 → 解決 → プロセス → 事例）
4. **CASES** — 事例グリッド（業種別フィルター付き）
5. **COMPANY** — 会社概要テーブル + 認証
6. **NEWS** — シンプルなリスト
7. **CONTACT** — フォーム + 2カラムCTA

### Company Data
- 会社名: NEXUS STRATEGY株式会社
- 設立: 2016年
- 支援企業: 230社
- 成功率: 94%
- 拠点: 東京・大阪・福岡
- 従業員: 87名
- 事業: DX戦略立案・システム実装・組織変革支援

---

## 5. WORKFLOW

1. fonts宣言（Noto Serif JP + Noto Sans JP + Inter）
2. 白背景・薄青セクション背景の構造を先に決める
3. 見出しコピーを先に書く（短く、格があるか確認）
4. `references/tokens.md` でカラー・タイポを確認
5. `references/components.md` でコンポーネントを実装

---

## 6. REFERENCE FILES

- `references/tokens.md` — フォント・カラー・余白・影・角丸・グラデーション
- `references/components.md` — ナビ・ヒーロー・カード・ボタン・テーブル・CTA・フッター
