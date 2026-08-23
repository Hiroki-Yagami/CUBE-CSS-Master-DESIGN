```markdown
# DESIGN SYSTEM MASTER SPECIFICATION

本システムは、メディアクエリ（画面幅の場当たり的な上書き）への依存を排除し、**「数式による自律計算」「コンテキスト適応」「CUBE CSSアーキテクチャ」**に基づいて構築する。

---

## 1. Core Principles

1. **Intrinsic Layout（内在的レイアウト）**
   ビューポートではなく、要素自身の制約（最小幅・最大幅・親コンテナ幅）に基づいてブラウザに自律計算させる。
2. **Context-Aware Styling（文脈適応）**
   コンポーネントは配置される親コンテナの幅（`@container`）とカラートークンのみを認識し、外部の画面サイズに依存しない。
3. **Mathematical Harmony（数式による調和）**
   カラー（OKLCH）、タイポグラフィ、スペーシングは固定値ではなく、比率と `clamp()` による連続可変スケールで管理する。
4. **CUBE Architecture**
   - **Composition**: レイアウト骨格（装飾を持たない）
   - **Utility**: 単一目的のヘルパークラス
   - **Block**: コンポーネント固有の装飾・状態（コンテナクエリを内包）
   - **Exception**: 状態による変化（`data-*` 属性）

---

## 2. Directory Structure

```text
styles/
├── tokens/
│   ├── colors.css         /* OKLCH パレット・セマンティック定義 */
│   ├── typography.css     /* Fluid Type Scale・組版ルール */
│   └── spaces.css         /* Fluid Space Scale */
├── composition/
│   ├── wrapper.css        /* 最大幅・中央寄せ */
│   ├── stack.css          /* 垂直リズム */
│   ├── auto-grid.css      /* 自律リピートグリッド */
│   ├── switcher.css       /* 閾値折り返しフレックス */
│   └── measure.css        /* 最適可読行長制御 */
├── utilities/
│   ├── visually-hidden.css
│   └── alignment.css
└── blocks/
    └── [component].css    /* Container Queriesを含むブロック装飾 */

```

---

## 3. Tokens Specification

### 3.1 Colors (`tokens/colors.css`)

OKLCH色空間を採用。基準色相（`--hue-primary`）の変更のみで、高コントラスト（WCAG AAA基準）を担保したライト／ダークモードを自律生成する。

```css
:root {
  /* Base Hue & Chroma */
  --hue-primary: 250;
  --chroma-primary: 0.16;
  --chroma-neutral: 0.015;

  /* Light Theme Semantics */
  --bg-surface: oklch(0.98 var(--chroma-neutral) var(--hue-primary));
  --bg-surface-raised: oklch(1 0 0);
  --border-subtle: oklch(0.88 var(--chroma-neutral) var(--hue-primary));

  --text-main: oklch(0.20 var(--chroma-neutral) var(--hue-primary));
  --text-muted: oklch(0.48 var(--chroma-neutral) var(--hue-primary));

  --color-primary: oklch(0.55 var(--chroma-primary) var(--hue-primary));
  --color-primary-hover: oklch(0.48 var(--chroma-primary) var(--hue-primary));
  --color-primary-contrast: oklch(0.99 0 0);
}

@media (prefers-color-scheme: dark) {
  :root {
    --bg-surface: oklch(0.16 var(--chroma-neutral) var(--hue-primary));
    --bg-surface-raised: oklch(0.22 var(--chroma-neutral) var(--hue-primary));
    --border-subtle: oklch(0.32 var(--chroma-neutral) var(--hue-primary));

    --text-main: oklch(0.94 var(--chroma-neutral) var(--hue-primary));
    --text-muted: oklch(0.70 var(--chroma-neutral) var(--hue-primary));

    --color-primary: oklch(0.68 var(--chroma-primary) var(--hue-primary));
    --color-primary-hover: oklch(0.75 var(--chroma-primary) var(--hue-primary));
    --color-primary-contrast: oklch(0.12 0 0);
  }
}

```

### 3.2 Typography & Japanese Typesetting (`tokens/typography.css`)

```css
:root {
  /* Fluid Modular Scale (320px〜1200px) */
  --step--1: clamp(0.8333rem, 0.81rem + 0.11vw, 0.88rem);   /* Caption */
  --step-0:  clamp(1.0000rem, 0.95rem + 0.23vw, 1.125rem);  /* Body */
  --step-1:  clamp(1.2000rem, 1.11rem + 0.43vw, 1.4063rem); /* H4 */
  --step-2:  clamp(1.4400rem, 1.29rem + 0.73vw, 1.7578rem); /* H3 */
  --step-3:  clamp(1.7280rem, 1.50rem + 1.14vw, 2.1973rem); /* H2 */
  --step-4:  clamp(2.0736rem, 1.74rem + 1.69vw, 2.7466rem); /* H1 */
  --step-5:  clamp(2.4883rem, 2.00rem + 2.43vw, 3.4332rem); /* Display */

  /* Leading (Line Height) */
  --leading-flat: 1.15;  /* Large Display / H1 */
  --leading-tight: 1.35; /* H2 / H3 */
  --leading-normal: 1.75;/* Body */

  /* Font Stack */
  --font-sans: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, 
               "Hiragino Sans", "Hiragino Kaku Gothic ProN", "Yu Gothic Medium", 
               sans-serif;
  --font-mono: "SF Mono", "Cascadia Code", Consolas, monospace;
}

body {
  font-family: var(--font-sans);
  font-size: var(--step-0);
  line-height: var(--leading-normal);
  color: var(--text-main);
  background-color: var(--bg-surface);
  
  /* Japanese Typography Optimization */
  font-feature-settings: "palt" 1;
  word-break: auto-phrase;
  overflow-wrap: break-word;
}

h1, .text-step-4, .text-step-5 {
  font-size: var(--step-4);
  line-height: var(--leading-flat);
  letter-spacing: -0.02em;
}

h2, .text-step-3 {
  font-size: var(--step-3);
  line-height: var(--leading-tight);
}

```

### 3.3 Spaces (`tokens/spaces.css`)

```css
:root {
  --space-2xs: clamp(0.25rem, 0.23rem + 0.11vw, 0.38rem);
  --space-xs:  clamp(0.50rem, 0.45rem + 0.23vw, 0.75rem);
  --space-sm:  clamp(0.75rem, 0.68rem + 0.34vw, 1.13rem);
  --space-md:  clamp(1.00rem, 0.82rem + 0.91vw, 1.75rem);
  --space-lg:  clamp(1.50rem, 1.20rem + 1.50vw, 2.75rem);
  --space-xl:  clamp(2.00rem, 1.55rem + 2.27vw, 4.00rem);
}

```

---

## 4. Composition Primitives (`styles/composition/`)

レイアウト制御は以下のプリミティブのみを組み合わせる。これらに色やフォントを直接記述してはならない。

### 4.1 `.wrapper` (最大幅制御)

```css
.wrapper {
  inline-size: min(100% - (var(--space-md) * 2), 1200px);
  margin-inline: auto;
}

```

### 4.2 `.stack` (垂直リズム)

```css
.stack {
  display: flex;
  flex-direction: column;
  justify-content: flex-start;
}
.stack > * + * {
  margin-block-start: var(--space-stack, var(--space-md));
}
.stack-spread > :last-child {
  margin-block-start: auto;
}

```

### 4.3 `.auto-grid` (自律グリッド)

```css
.auto-grid {
  display: grid;
  grid-template-columns: repeat(
    auto-fill,
    minmax(min(100%, var(--grid-min, 280px)), 1fr)
  );
  gap: var(--space-grid, var(--space-md));
}

```

### 4.4 `.switcher` (閾値フレックス)

```css
.switcher {
  display: flex;
  flex-wrap: wrap;
  gap: var(--space-md);
}
.switcher > * {
  flex-grow: 1;
  flex-basis: calc((var(--switcher-threshold, 40rem) - 100%) * 999);
}

```

### 4.5 `.measure-long` / `.measure-short` (可読行長)

```css
.measure-long  { max-inline-size: 65ch; }
.measure-short { max-inline-size: 40ch; }

```

---

## 5. Block & Component Rules

1. **Container Queriesを基本とする**
レスポンシブな変形が必要なコンポーネントは、必ず親に `container-type: inline-size` を設定し、自身の中で `@container` ルールを閉じる。
2. **状態変化は `data-*` 属性（Exception）で管理する**
クラス名の乱立（`card--featured` など）を避け、セマンティックな属性セレクタ（`card[data-state="featured"]`）でスタイリングする。

### 5.1 コンポーネント実装テンプレート例 (`blocks/card.css`)

```css
.card-container {
  container-type: inline-size;
}

.card {
  padding: var(--space-md);
  background-color: var(--bg-surface-raised);
  border: 1px solid var(--border-subtle);
  border-radius: 8px;
}

@container (min-width: 420px) {
  .card__content {
    display: grid;
    grid-template-columns: auto 1fr;
    gap: var(--space-md);
    align-items: center;
  }
}

/* Exception */
.card[data-state="featured"] {
  border-color: var(--color-primary);
  background-color: oklch(from var(--color-primary) l c h / 0.05);
}

```

---

## 6. Prohibited Practices（禁止事項）

* ❌ **メディアクエリ（`@media (min-width: ...)`）によるレイアウト微調整の乱用**
（`prefers-color-scheme` や `prefers-reduced-motion` などのシステム設定取得以外では原則使用しない）
* ❌ **要素への固定値（`px`）マージンの直接指定**
（必ず `.stack` や `.auto-grid` の gap/flow 変数を経由する）
* ❌ **コンポーネント（Block）内でのレイアウト位置決め**
（コンポーネント自身に `margin: 0 auto` や絶対配置を持たせず、Composition に委ねる）
* ❌ **コントラスト計算を無視したRGB/HEXのハードコード**

```

```
