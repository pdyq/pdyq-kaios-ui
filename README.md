# pdyq-kaios-ui

A small, CSS-only KaiOS interface kit shared by
[Qaaf](https://github.com/pdyq/Qaaf),
[Saad](https://github.com/pdyq/Saad), and
[Ayn](https://github.com/pdyq/Ayn).

Repository: https://github.com/pdyq/pdyq-kaios-ui

This package owns the common look, not behavior. It provides design tokens and component CSS. Each app keeps its own JavaScript key handling, focus indexes, and screen state.

## Install

KaiOS apps are self-contained ZIPs, so each app vendors its own copy:

```sh
cp pdyq-kaios-ui/kaios-ui.css vendor/kaios-ui/kaios-ui.css
```

Load the kit before the app stylesheet:

```html
<link rel="stylesheet" href="vendor/kaios-ui/kaios-ui.css" />
<link rel="stylesheet" href="css/base.css" />
```

Do not fork kit component rules into app CSS. App-specific styles belong in the app's own stylesheet.

## Themes and accents

Set both attributes on `html` and `body`:

```html
<html data-theme="light" data-accent="purple">
```

- `data-theme`: `light`, `dark`, `paper`
- `data-accent`: `red`, `orange`, `yellow`, `green`, `aqua`, `blue`, `purple`, `pink`, `monochrome`

## Tokens

| Token | Purpose |
| --- | --- |
| `--kai-accent` | Primary action color |
| `--kai-accent-strong` | Text/link/header accent |
| `--kai-accent-tint` | Soft accent fill |
| `--kai-focus-bg` | Focused row/control background |
| `--kai-focus-text` | Focused row/control text |
| `--kai-bg` | App background |
| `--kai-surface` | Row/card surface |
| `--kai-surface-subtle` | Search/header/softkey fill |
| `--kai-paper` | Reader-paper surface |
| `--kai-text` | Primary text |
| `--kai-text-muted` | Secondary text |
| `--kai-text-inverted` | Text on accent/focus |
| `--kai-border` | Hairline borders |
| `--kai-danger` | Destructive actions |
| `--kai-softkey-bg` | Softkey bar background |
| `--kai-softkey-text` | Softkey text |
| `--kai-font-ui` | UI font stack |
| `--kai-font-h1` | Header 17px |
| `--kai-font-primary` | Primary/body 17px |
| `--kai-font-secondary` | Secondary 14px |
| `--kai-font-tertiary` | Tertiary 12px |
| `--kai-font-tab` | Tab 16px |
| `--kai-font-separator` | Separator 14px |
| `--kai-font-softkey` | Softkey 14px |
| `--kai-header-height` | 36px |
| `--kai-softkey-height` | 28px |
| `--kai-tab-height` | 32px |
| `--kai-row-height` | 52px |
| `--kai-row-height-compact` | 34px |

Reader-only tokens such as tajweed colors, paper text, and player colors stay in the app.

## Focus convention

The kit styles `.is-focused`; it does not move focus.

```html
<div class="kai-list-row is-focused">
  <div class="kai-list-row-text">
    <div class="kai-list-row-primary">Focused row</div>
    <div class="kai-list-row-secondary">Secondary text</div>
  </div>
</div>
```

Each app's key handler adds/removes `is-focused` and keeps its own selected index.

## Components

### Shell

```html
<div class="kai-app">
  <header class="kai-header">
    <div class="kai-header-title">Title</div>
  </header>
  <main class="view"><!-- app view --></main>
  <footer class="kai-softkey-bar">
    <span class="kai-softkey-left">Back</span>
    <span class="kai-softkey-center">OK</span>
    <span class="kai-softkey-right">Options</span>
  </footer>
</div>
```

### List rows

```html
<div class="kai-list-row">
  <div class="kai-list-row-text">
    <div class="kai-list-row-primary">Primary</div>
    <div class="kai-list-row-secondary">Secondary</div>
  </div>
  <span class="kai-row-badge">12</span>
  <span class="kai-row-chevron">›</span>
</div>

<div class="kai-list-row is-compact">
  <div class="kai-list-row-primary">Compact list row</div>
</div>
```

### Search

```html
<div class="kai-search-field">
  <input class="kai-search-field-input" type="search" placeholder="Search..." />
  <span class="kai-search-field-count">3</span>
</div>
```

### Controls

```html
<span class="kai-radio-btn is-checked"><span class="kai-radio-dot"></span></span>
<span class="kai-checkbox-btn is-checked">✓</span>
```

### Tabs and separators

```html
<div class="kai-tab-bar">
  <div class="kai-tab is-active">Global</div>
  <div class="kai-tab">Mushaf</div>
  <div class="kai-tab">List</div>
  <div class="kai-tab">Player</div>
</div>
<div class="kai-separator">Section</div>
```

### Dialog

A bottom-sheet confirmation surface. The app keeps the softkey bar visible below it.

```html
<div class="kai-dialog-backdrop">
  <div class="kai-dialog">
    <div class="kai-dialog-title">Download Surah?</div>
    <div class="kai-dialog-body">
      <div class="kai-dialog-primary">1. Al-Fatihah</div>
      <div class="kai-dialog-secondary">7 ayahs</div>
    </div>
  </div>
</div>
```

### Sheet

```html
<div class="kai-sheet-backdrop">
  <div class="kai-sheet">
    <div class="kai-sheet-title">Title</div>
    <div class="kai-sheet-body">
      <div class="kai-sheet-primary">Primary</div>
      <div class="kai-sheet-sub">Secondary</div>
    </div>
  </div>
</div>
```

### Toast

```html
<div class="kai-toast is-visible">Saved</div>
```

### Empty message

```html
<div class="kai-empty-message">No results</div>
```

## Saad migration notes

Saad is not migrated yet. When it is, the mapping is:

- Existing `--kai-bg`, `--kai-accent`, `--kai-surface`, `--kai-text` already match kit tokens.
- Replace local header/softkey chrome with `.kai-header` / `.kai-softkey-bar`.
- Map `.setting-group` and `#prayer-list li` to `.kai-list-row`; use `.is-compact` for the 34px prayer rows and app-specific flex modifiers where the list fills the screen.
- Keep Saad's prayer calculations, alarm logic, and key handling. The kit does not own behavior.
- Remove the unused copied `kaios-native-ui.*` files if the kit replaces them.
