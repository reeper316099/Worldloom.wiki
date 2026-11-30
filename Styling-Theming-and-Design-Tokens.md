# Styling, Theming and Design Tokens

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [apps/web/src/styles.css](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/styles.css)

</details>



## Purpose and Scope

This page documents the styling architecture, theming engine, design token system, and layout styles implemented in the Worldloom React frontend ([apps/web/src/styles.css](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/styles.css)). Worldloom uses a lightweight, zero-runtime CSS custom property architecture rather than heavy utility frameworks or CSS-in-JS libraries. This design enables fast rendering, smooth light/dark mode switching, responsive typography adjustment, compact density modes, and robust layout management for both the desktop app shell and prose-heavy lore documents.

Sources: [apps/web/src/styles.css:1-72](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/styles.css#L1-L72)

---

## Design Tokens and CSS Custom Properties

The styling system is rooted in CSS custom properties defined on `:root` and selector attributes ([apps/web/src/styles.css:1-18](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/styles.css#L1-L18)). These design tokens govern colors, typography, spacing, shadows, and radii consistently across the application.

### Core Token Categories

* **Color Palette:** Semantic color assignments such as `--bg`, `--surface`, `--surface-2`, `--border`, `--text`, and `--text-muted`. Accent colors include `--primary`, `--secondary`, `--accent`, `--success`, `--warning`, and `--danger`.
* **Elevation & Shadow:** Layered depth is achieved via `--shadow-sm`, `--shadow-md`, and `--shadow-lg`, alongside custom glow effects like `--glow-accent` ([apps/web/src/styles.css:7-10](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/styles.css#L7-L10)).
* **Radii & Spacing:** Standardized border radius tokens (`--radius-sm`, `--radius-md`, `--radius-lg`) and spacing scales (`--space-1` through `--space-6`) ([apps/web/src/styles.css:6-12](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/styles.css#L6-L12)).
* **Typography:** Font families separated by context (`--font-ui` for application chrome, `--font-read` for lore reading screens, and `--mono` for code/data blocks) ([apps/web/src/styles.css:13-15](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/styles.css#L13-L15)).

```mermaid
graph TD
    Root[":root Selector"] --> Colors["Color Tokens (--primary, --surface, --bg)"]
    Root --> Spacing["Spacing & Layout (--space-1 to --space-6)"]
    Root --> Shadows["Elevation Shadows (--shadow-sm, --shadow-md)"]
    Root --> Typography["Typography Families (--font-ui, --font-read, --mono)"]
    
    Colors --> ThemeOverrides["Theme AttrOverrides ([data-theme='light'])"]
    Typography --> FontModes["Font Modifiers ([data-read='serif'])"]
    Spacing --> DensityModes["Density Modifiers ([data-density='compact'])"]
```

Sources: [apps/web/src/styles.css:1-27](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/styles.css#L1-L27)

Sources: [apps/web/src/styles.css:1-27](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/styles.css#L1-L27)

---

## Theme Engine, Density, and Reading Modes

Worldloom supports dynamic runtime adaptation of its UI appearance through HTML data attributes (`data-theme`, `data-read`, and `data-density`) applied to root elements.

### Theme Modes

* **Dark Theme (Default):** Activated via `[data-theme='dark']` or the default `:root` ruleset. Implies high-contrast dark backgrounds (`--bg: #0d0e14`, `--surface: #151722`) optimized for low-light lore writing sessions ([apps/web/src/styles.css:1-5](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/styles.css#L1-L5)).
* **Light Theme:** Activated via `[data-theme='light']`. Redefines background, surface, and border variables to high-legibility light variants (`--bg: #f5f6fb`, `--surface: #ffffff`) ([apps/web/src/styles.css:19-25](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/styles.css#L19-L25)).

### Reading Fonts and Density

* **Serif Reading Font:** When `[data-read='serif']` is toggled on the document root, `--font-read` shifts from sans-serif (`Inter Variable`) to a literary serif stack (`Literata Variable, Georgia, serif`) ([apps/web/src/styles.css:26](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/styles.css#L26)).
* **Compact Density:** When `[data-density='compact']` is active, padding multipliers (`--pad: .6`) and base font sizing (`--fs: 14px`) scale down form elements, buttons, and row heights for high-density information displays ([apps/web/src/styles.css:27](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/styles.css#L27)).

```mermaid
graph TD
    DOM["DOM Root Elements"] --> AttrTheme["data-theme attribute"]
    DOM --> AttrRead["data-read attribute"]
    DOM --> AttrDensity["data-density attribute"]

    AttrTheme --> CSSDark["Dark Theme Variables"]
    AttrTheme --> CSSLight["Light Theme Variables"]

    AttrRead --> SerifFont["Literata / Georgia Serif Font"]
    AttrDensity --> CompactMode["Reduced Padding & 14px Font Scale"]
```

Sources: [apps/web/src/styles.css:1-27](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/styles.css#L1-L27)

Sources: [apps/web/src/styles.css:1-27](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/styles.css#L1-L27)

---

## Shell, Layout, and Prose Architecture

The application layout separates the desktop/browser shell structure from the document reading area (`.prose`).

### Shell and Layout Classes

* **`.shell`:** A CSS Grid container defining a fixed top-bar and a flexible scrolling main body (`grid-template-rows: auto 1fr`) ([apps/web/src/styles.css:44](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/styles.css#L44)).
* **`.topbar`:** A sticky glassmorphic navigation header incorporating blur filters (`backdrop-filter: blur(14px)`) and breadcrumb components ([apps/web/src/styles.css:45](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/styles.css#L45)).
* **`.main`:** The primary scroll container with responsive padding clamps (`padding: var(--space-5) clamp(16px, 4vw, 48px)`) ([apps/web/src/styles.css:50](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/styles.css#L50)).
* **`.cols` & `.grid`:** Responsive layout primitives supporting multi-column sidebars and auto-fill card grids ([apps/web/src/styles.css:53-58](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/styles.css#L53-L58)).

### Prose Layout

The `.prose` class formats rendered Markdown documents with tailored typography rules, paragraph spacing (`line-height: 1.75`), constrained line lengths (`max-width: 72ch`), and custom styling for blockquotes, code blocks, tables, and wikilinks ([apps/web/src/styles.css:67-72](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/styles.css#L67-L72)). Wikilinks are categorized into standard links, `.redlink` (broken/missing pages), and `.gated` (spoiler-restricted entries) ([apps/web/src/styles.css:72](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/styles.css#L72)).

```mermaid
graph TD
    Shell[".shell Grid Container"] --> Topbar[".topbar Header"]
    Shell --> Main[".main Scroll Container"]
    
    Main --> Wrap[".wrap Centered Container"]
    Wrap --> Cols[".cols Two-Column Layout"]
    Cols --> Content["Primary Lore Content"]
    Cols --> Rail[".rail Sidebar / Infobox"]

    Content --> Prose[".prose Markdown Render Engine"]
    Prose --> Wikilinks["Wikilinks & Gated References"]
```

Sources: [apps/web/src/styles.css:44-72](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/styles.css#L44-L72)

Sources: [apps/web/src/styles.css:44-72](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/styles.css#L44-L72)

---

## Component and Utility Styles

Worldloom provides baseline styling for standard interactive elements, ensuring consistency without framework overhead:

* **Inputs and Controls:** `<input>`, `<select>`, and `<textarea>` elements inherit design tokens for surface background, borders, rounded corners, and focus states with glowing accent rings ([apps/web/src/styles.css:34-36](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/styles.css#L34-L36)).
* **Buttons (`.btn`):** Flexible button components supporting `.primary` (gradient fill, shadow), `.ghost` (transparent background), and `.danger` states with hover transitions ([apps/web/src/styles.css:37-41](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/styles.css#L37-L41)).
* **Accessibility:** Built-in support for `--reduce-motion` media queries that disable transitions/animations and standardized `:focus-visible` outlines ([apps/web/src/styles.css:32-33](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/styles.css#L32-L33)).

Sources: [apps/web/src/styles.css:32-42](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/styles.css#L32-L42)

---
