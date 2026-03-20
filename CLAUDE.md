# NOVA Design System — Claude Code Context

ID.me's NOVA design system. Use this file as the source of truth when building
any ID.me product UI. Follow every rule below exactly. When in doubt, refer to
the token names and component APIs listed here before reaching for custom CSS.

---

## 1. Design Tokens

### 1.1 Color — Brand

| Token | Hex | Usage |
|---|---|---|
| `--color-brand-forest` | `#1B4332` | Primary actions, active states, filled buttons |
| `--color-brand-forest-dark` | `#143327` | Hover on forest elements |
| `--color-brand-forest-light` | `#2D6A4F` | Secondary forest accent |
| `--color-brand-sage` | `#D6E8DD` | Subtle backgrounds, selected row tints |
| `--color-brand-sage-dark` | `#B8D4C2` | Hover on sage surfaces |
| `--color-brand-sage-light` | `#EAF4EE` | Lightest sage, page backgrounds |
| `--color-brand-white` | `#FFFFFF` | Card surfaces, modal backgrounds |

### 1.2 Color — Neutrals (Gray scale)

| Token | Hex | Common usage |
|---|---|---|
| `--color-gray-950` | `#0A0A0A` | Rarely used — max contrast |
| `--color-gray-900` | `#171717` | Primary body text |
| `--color-gray-800` | `#262626` | Headings |
| `--color-gray-700` | `#404040` | Secondary headings, labels |
| `--color-gray-600` | `#525252` | Secondary / helper text |
| `--color-gray-500` | `#737373` | Placeholder text, disabled labels |
| `--color-gray-400` | `#A3A3A3` | Icons (inactive), dividers |
| `--color-gray-300` | `#D4D4D4` | Input borders (default) |
| `--color-gray-200` | `#E5E5E5` | Surface borders, separators |
| `--color-gray-100` | `#F5F5F5` | Page background, zebra rows |
| `--color-gray-50`  | `#FAFAFA` | Hover on already-light surfaces |

### 1.3 Color — Semantic

| Token | Hex | Usage |
|---|---|---|
| `--color-error-700` | `#B91C1C` | Error text |
| `--color-error-500` | `#EF4444` | Error icon, border |
| `--color-error-100` | `#FEE2E2` | Error background tint |
| `--color-success-700` | `#15803D` | Success text |
| `--color-success-500` | `#22C55E` | Success icon, border |
| `--color-success-100` | `#DCFCE7` | Success background tint |
| `--color-warning-700` | `#B45309` | Warning text |
| `--color-warning-500` | `#F59E0B` | Warning icon, border |
| `--color-warning-100` | `#FEF3C7` | Warning background tint |
| `--color-info-700` | `#1D4ED8` | Info text |
| `--color-info-500` | `#3B82F6` | Info icon, border |
| `--color-info-100` | `#DBEAFE` | Info background tint |

### 1.4 Color — Interactive states

| Token | Usage |
|---|---|
| `--color-focus-ring` | Keyboard focus outline (3 px, offset 2 px) |
| `--color-overlay` | Modal backdrop (`rgba(0,0,0,0.4)`) |
| `--color-disabled-bg` | `--color-gray-100` |
| `--color-disabled-text` | `--color-gray-400` |

---

## 2. Typography

**Font family:** Inter (loaded via `https://rsms.me/inter/inter.css`).
Fall-back stack: `Inter, system-ui, -apple-system, sans-serif`.

### 2.1 Type scale

| Token | Size | Weight | Line-height | Usage |
|---|---|---|---|---|
| `--text-display` | 36 px | 700 | 1.2 | Hero/splash headings |
| `--text-h1` | 30 px | 700 | 1.25 | Page titles |
| `--text-h2` | 24 px | 600 | 1.3 | Section headings |
| `--text-h3` | 20 px | 600 | 1.35 | Card headings |
| `--text-h4` | 16 px | 600 | 1.4 | Sub-section labels |
| `--text-body-lg` | 16 px | 400 | 1.5 | Default body copy |
| `--text-body-md` | 14 px | 400 | 1.5 | Secondary body, table cells |
| `--text-body-sm` | 12 px | 400 | 1.5 | Captions, helper text |
| `--text-label-lg` | 14 px | 500 | 1.4 | Form labels |
| `--text-label-md` | 12 px | 500 | 1.4 | Badges, tabs |
| `--text-label-sm` | 11 px | 500 | 1.4 | Micro-labels |
| `--text-code` | 13 px | 400 | 1.6 | Code snippets (`monospace`) |

### 2.2 Rules

- **Never** set raw `font-size` in px — map to a scale token.
- Heading levels must be sequential (no skipping `h2` → `h4`).
- Body text color is always `--color-gray-900`; secondary copy `--color-gray-600`.
- Max line length for readable prose: 72 ch.

---

## 3. Spacing — 8-point Grid

All spacing must be a multiple of 8 px (or the 4 px half-step where needed).

| Token | Value | Common usage |
|---|---|---|
| `--space-1` | 4 px | Icon padding, tight inline gap |
| `--space-2` | 8 px | Default inline gap, icon-to-label |
| `--space-3` | 12 px | Input inner padding (vertical) |
| `--space-4` | 16 px | Card inner padding, form field gap |
| `--space-5` | 20 px | — |
| `--space-6` | 24 px | Section gap, modal padding |
| `--space-8` | 32 px | Page section gap |
| `--space-10` | 40 px | Large section gap |
| `--space-12` | 48 px | Hero padding |
| `--space-16` | 64 px | Page-level vertical rhythm |

**Rule:** never use `margin`/`padding` values not in this table unless you have
an explicit design exception. Prefer `gap` in flex/grid over individual margins.

---

## 4. Border, Radius & Shadow

| Token | Value | Usage |
|---|---|---|
| `--radius-sm` | 4 px | Badges, tags, small chips |
| `--radius-md` | 8 px | Inputs, buttons, small cards |
| `--radius-lg` | 12 px | Cards, panels |
| `--radius-xl` | 16 px | Modals, drawers |
| `--radius-full` | 9999 px | Pill buttons, avatars |
| `--border-default` | `1px solid var(--color-gray-300)` | Default input/card border |
| `--border-subtle` | `1px solid var(--color-gray-200)` | Dividers, section separators |
| `--shadow-sm` | `0 1px 2px rgba(0,0,0,0.05)` | Subtle card lift |
| `--shadow-md` | `0 4px 6px rgba(0,0,0,0.07)` | Cards, dropdowns |
| `--shadow-lg` | `0 10px 24px rgba(0,0,0,0.1)` | Modals, popovers |

---

## 5. Fragno Web Components (stable)

Fragno is loaded as ES modules from the local `fragno/` folder:

```html
<link rel="stylesheet" href="fragno/tokens-light.css">
<link rel="stylesheet" href="fragno/fragno.css">
<script type="module" src="fragno/fragno.js"></script>
```

### 5.1 `<fragno-button>`

```html
<!-- Primary -->
<fragno-button hierarchy="primary" size="md" label="Save changes"></fragno-button>

<!-- Secondary -->
<fragno-button hierarchy="secondary" size="md" label="Cancel"></fragno-button>

<!-- Tertiary (ghost) -->
<fragno-button hierarchy="tertiary" size="sm" label="Learn more"></fragno-button>

<!-- Destructive -->
<fragno-button hierarchy="danger" size="md" label="Delete"></fragno-button>

<!-- With leading icon -->
<fragno-button hierarchy="primary" size="md" label="Add user" icon-left="plus"></fragno-button>

<!-- Icon-only -->
<fragno-button hierarchy="tertiary" size="sm" icon="ellipsis-vertical" aria-label="More options"></fragno-button>

<!-- Disabled -->
<fragno-button hierarchy="primary" size="md" label="Submit" disabled></fragno-button>
```

**Props:** `hierarchy` (primary | secondary | tertiary | danger), `size` (sm | md | lg), `label`, `icon`, `icon-left`, `icon-right`, `disabled`, `loading`.
**Events:** `fragno-button-click`.

### 5.2 `<fragno-input>`

```html
<!-- Default -->
<fragno-input label="Email address" placeholder="you@example.com" type="email"></fragno-input>

<!-- With helper text -->
<fragno-input label="Username" helper-text="Must be 3–20 characters"></fragno-input>

<!-- Error state -->
<fragno-input label="Password" type="password" error="Password is required"></fragno-input>

<!-- Disabled -->
<fragno-input label="Account ID" value="IDM-00123" disabled></fragno-input>

<!-- Search variant -->
<fragno-input type="search" placeholder="Search communities" icon-left="magnifying-glass"></fragno-input>
```

**Props:** `label`, `placeholder`, `type`, `value`, `helper-text`, `error`, `disabled`, `required`, `icon-left`, `icon-right`, `size` (sm | md | lg).
**Events:** `fragno-input-change` → `event.detail.value`.

### 5.3 `<fragno-select>`

```html
<fragno-select label="Role" placeholder="Select a role">
  <fragno-option value="admin">Admin</fragno-option>
  <fragno-option value="member">Member</fragno-option>
  <fragno-option value="viewer">Viewer</fragno-option>
</fragno-select>

<!-- With error -->
<fragno-select label="Policy type" error="Required"></fragno-select>
```

**Props:** `label`, `placeholder`, `value`, `disabled`, `error`, `required`.
**Events:** `fragno-select-change` → `event.detail.value`.

### 5.4 `<fragno-badge>`

```html
<!-- Semantic colors -->
<fragno-badge color="gray"    size="sm" label="Draft"></fragno-badge>
<fragno-badge color="green"   size="sm" label="Active"></fragno-badge>
<fragno-badge color="red"     size="sm" label="Error"></fragno-badge>
<fragno-badge color="yellow"  size="sm" label="Warning"></fragno-badge>
<fragno-badge color="blue"    size="sm" label="Info"></fragno-badge>

<!-- With icon -->
<fragno-badge color="green" size="sm" label="Selected" icon="check"></fragno-badge>
```

**Props:** `color` (gray | green | red | yellow | blue | purple), `size` (sm | md), `label`, `icon`.

### 5.5 `<fragno-alert>`

```html
<fragno-alert variant="info"    title="Heads up"    message="Your session expires in 10 minutes."></fragno-alert>
<fragno-alert variant="success" title="Saved"       message="Changes have been published."></fragno-alert>
<fragno-alert variant="warning" title="Review needed" message="Two communities need attention." dismissible></fragno-alert>
<fragno-alert variant="error"   title="Failed"      message="Could not save. Try again." dismissible></fragno-alert>
```

**Props:** `variant` (info | success | warning | error), `title`, `message`, `dismissible`.
**Events:** `fragno-alert-dismiss`.

### 5.6 `<fragno-modal>` / `<fragno-dialog>`

```html
<fragno-modal id="create-modal" heading="Create policy" alignment="left">
  <div slot="body">
    <fragno-input label="Policy name" placeholder="e.g. ID Verification"></fragno-input>
    <fragno-select label="Policy type" placeholder="Choose type">
      <fragno-option value="community">Community</fragno-option>
      <fragno-option value="sso">SSO</fragno-option>
    </fragno-select>
    <fragno-input label="Description" placeholder="Optional"></fragno-input>
  </div>
  <fragno-button slot="secondary-action" hierarchy="secondary" label="Cancel"></fragno-button>
  <fragno-button slot="primary-action"   hierarchy="primary"   label="Create policy"></fragno-button>
</fragno-modal>
```

**Open/close via JS:**
```js
document.getElementById('create-modal').setAttribute('open', '');
document.getElementById('create-modal').removeAttribute('open');
```

**Props:** `heading`, `alignment` (left | center), `size` (sm | md | lg), `open`.
**Slots:** `body`, `primary-action`, `secondary-action`, `header-action`.
**Events:** `fragno-modal-close`.

### 5.7 `<fragno-tabs>`

```html
<fragno-tabs active-tab="communities">
  <fragno-tab id="all"         label="All policies"></fragno-tab>
  <fragno-tab id="communities" label="Communities filter"></fragno-tab>
  <fragno-tab id="sso"         label="SSO"></fragno-tab>
</fragno-tabs>
```

**Events:** `fragno-tab-change` → `event.detail.tabId`.

### 5.8 `<fragno-card>`

```html
<!-- Basic card shell -->
<fragno-card>
  <div slot="header">
    <h3>Card title</h3>
  </div>
  <div slot="body">
    <p>Card content goes here.</p>
  </div>
  <div slot="footer">
    <fragno-button hierarchy="secondary" size="sm" label="View details"></fragno-button>
  </div>
</fragno-card>

<!-- Selectable / toggle card -->
<fragno-card selectable selected>
  <div slot="body">Community A</div>
</fragno-card>
```

**Props:** `selectable`, `selected`, `disabled`.
**Events:** `fragno-card-select` → `event.detail.selected` (boolean).

### 5.9 `<fragno-checkbox>` / `<fragno-radio>` / `<fragno-toggle>`

```html
<fragno-checkbox label="Enable SSO" checked></fragno-checkbox>
<fragno-checkbox label="Agree to terms" required error="Required"></fragno-checkbox>

<fragno-radio name="role" value="admin"  label="Admin"></fragno-radio>
<fragno-radio name="role" value="member" label="Member" checked></fragno-radio>

<fragno-toggle label="Notifications" checked></fragno-toggle>
```

**Events:** `fragno-change` → `event.detail.checked` / `event.detail.value`.

### 5.10 `<fragno-tooltip>`

```html
<fragno-tooltip content="Permanently removes the policy" placement="top">
  <fragno-button hierarchy="danger" size="sm" label="Delete"></fragno-button>
</fragno-tooltip>
```

**Props:** `content`, `placement` (top | bottom | left | right).

### 5.11 `<fragno-spinner>` / `<fragno-skeleton>`

```html
<fragno-spinner size="md" label="Loading..."></fragno-spinner>

<fragno-skeleton width="200px" height="16px" radius="4px"></fragno-skeleton>
<fragno-skeleton width="100%" height="80px" radius="8px"></fragno-skeleton>
```

### 5.12 `<fragno-avatar>`

```html
<fragno-avatar name="Kim Manalo" size="md"></fragno-avatar>
<fragno-avatar src="/avatars/kim.jpg" name="Kim Manalo" size="lg"></fragno-avatar>
```

**Props:** `src`, `name` (used for initials fallback + alt), `size` (xs | sm | md | lg | xl).

### 5.13 `<fragno-divider>`

```html
<fragno-divider></fragno-divider>
<fragno-divider label="Or continue with"></fragno-divider>
```

---

## 6. Provisional Components

These components are built on NOVA tokens but are **not yet in the Fragno npm
package**. Implement them as hand-rolled Web Components or plain HTML + CSS,
following the token system exactly. Mark them with a `<!-- PROVISIONAL -->` comment.

### 6.1 `<nova-data-table>`

A sortable, paginated data table.

```html
<!-- PROVISIONAL -->
<nova-data-table
  id="policies-table"
  selectable
  sortable
  pagination
  page-size="20">
  <nova-col field="name"   header="Policy name" sortable></nova-col>
  <nova-col field="type"   header="Type"></nova-col>
  <nova-col field="status" header="Status"></nova-col>
  <nova-col field="updated" header="Last updated" sortable></nova-col>
</nova-data-table>
```

**Expected token usage:**
- Header bg: `--color-gray-50`
- Header text: `--text-label-md`, `--color-gray-700`
- Row border: `--border-subtle`
- Selected row bg: `--color-brand-sage-light`
- Sort icon color: `--color-gray-400` (inactive), `--color-brand-forest` (active)

### 6.2 `<nova-status-badge>`

Extends `<fragno-badge>` with a dot indicator.

```html
<!-- PROVISIONAL -->
<nova-status-badge status="active"></nova-status-badge>
<nova-status-badge status="pending"></nova-status-badge>
<nova-status-badge status="error"></nova-status-badge>
<nova-status-badge status="inactive"></nova-status-badge>
```

**Status → color mapping:**
| Status | `color` | Label |
|---|---|---|
| `active` | green | Active |
| `pending` | yellow | Pending |
| `error` | red | Error |
| `inactive` | gray | Inactive |
| `draft` | gray | Draft |

### 6.3 `<nova-empty-state>`

```html
<!-- PROVISIONAL -->
<nova-empty-state
  icon="folder-open"
  title="No policies yet"
  description="Create your first policy to get started."
  action-label="Create policy"
  action-id="create-policy-btn">
</nova-empty-state>
```

**Styling rules:**
- Container: `padding: var(--space-16)`, `text-align: center`
- Icon size: 48 px, color `--color-gray-300`
- Title: `--text-h3`, `--color-gray-800`, `margin-top: var(--space-4)`
- Description: `--text-body-md`, `--color-gray-500`, max-width 40 ch
- Action: `<fragno-button hierarchy="primary" size="md">`

### 6.4 `<nova-wizard>`

Multi-step flow container.

```html
<!-- PROVISIONAL -->
<nova-wizard id="setup-wizard" current-step="1">
  <nova-wizard-step step="1" label="Basic info"></nova-wizard-step>
  <nova-wizard-step step="2" label="Configuration"></nova-wizard-step>
  <nova-wizard-step step="3" label="Review"></nova-wizard-step>

  <div slot="step-1"><!-- step 1 content --></div>
  <div slot="step-2"><!-- step 2 content --></div>
  <div slot="step-3"><!-- step 3 content --></div>

  <div slot="actions">
    <fragno-button hierarchy="secondary" label="Back" id="wizard-back"></fragno-button>
    <fragno-button hierarchy="primary"  label="Next" id="wizard-next"></fragno-button>
  </div>
</nova-wizard>
```

**Step indicator colors:**
- Completed: `--color-brand-forest` fill, white check icon
- Current: `--color-brand-forest` border, white bg, forest number
- Upcoming: `--color-gray-300` border, `--color-gray-400` number

---

## 7. Layout Conventions

### 7.1 Page shell

```html
<div class="nova-page">
  <aside class="nova-sidebar"><!-- nav --></aside>
  <div class="nova-main">
    <header class="nova-topbar"><!-- top nav --></header>
    <main class="nova-content"><!-- page body --></main>
  </div>
</div>
```

```css
.nova-page    { display: flex; height: 100vh; overflow: hidden; }
.nova-sidebar { width: 240px; flex-shrink: 0; overflow-y: auto;
                background: var(--color-gray-900); color: var(--color-gray-100); }
.nova-main    { flex: 1; display: flex; flex-direction: column; overflow: hidden; }
.nova-topbar  { height: 56px; flex-shrink: 0; background: var(--color-brand-white);
                border-bottom: var(--border-subtle); }
.nova-content { flex: 1; overflow-y: auto; padding: var(--space-8); }
```

### 7.2 Card grid

```css
.nova-card-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
  gap: var(--space-4);
}
```

### 7.3 Form layout

```css
.nova-form { display: flex; flex-direction: column; gap: var(--space-4); }
.nova-form-row { display: grid; grid-template-columns: 1fr 1fr; gap: var(--space-4); }
```

---

## 8. Build Rules

### DO

- ✅ Always load `tokens-light.css` **before** `fragno.css` and `fragno.js`.
- ✅ Use Fragno components for all interactive leaf elements (buttons, inputs, selects, badges, alerts, modals).
- ✅ Use NOVA tokens for every color, spacing, radius, and shadow value.
- ✅ Apply `var(--color-focus-ring)` as the outline for any custom focusable element.
- ✅ Use semantic HTML elements (`<main>`, `<nav>`, `<section>`, `<aside>`, `<header>`) for structure.
- ✅ Add `aria-label` or `aria-labelledby` on all icon-only buttons and landmark regions.
- ✅ Listen for `fragno-*` custom events (not native `click`/`change`) on Fragno components.
- ✅ Mark provisional / hand-rolled components with `<!-- PROVISIONAL -->`.
- ✅ Use `type="module"` when loading `fragno.js`.

### DON'T

- ❌ Don't hardcode hex values — always use token variables.
- ❌ Don't use spacing values outside the 8-pt grid (e.g. `padding: 5px`, `margin: 3px`).
- ❌ Don't override Fragno shadow-DOM internals via `::part()` unless absolutely necessary and documented.
- ❌ Don't use native `<button>`, `<input>`, `<select>` elements when a Fragno equivalent exists.
- ❌ Don't mix `em`/`rem`-based spacing with the `px`-based space tokens — pick one system per project.
- ❌ Don't import from `https://packages.idme.co` without configuring the internal CA cert (see §10).
- ❌ Don't skip heading levels in the document outline.
- ❌ Don't add `class` attributes to Fragno Web Components for styling — use `style` props or CSS custom properties.
- ❌ Don't use `z-index` values higher than 1000 for overlays (Fragno modals use 999).

---

## 9. Accessibility Baseline

- Contrast: 4.5:1 minimum for normal text, 3:1 for large text (≥ 18 px bold or ≥ 24 px regular).
- Every form field must have a visible `<label>` or `label` prop — no `placeholder`-only fields.
- All images must have `alt` text; decorative images get `alt=""`.
- Interactive elements must be keyboard-reachable (test with Tab, Enter, Space, Escape, arrow keys).
- Dynamic content changes (toast, alert, count updates) must use `aria-live="polite"` or `aria-live="assertive"`.
- Focus must never be trapped outside an open modal.

---

## 10. Local Dev Setup

Fragno is distributed via an internal Artifactory registry at
`https://packages.idme.co`. The registry uses an internally-signed TLS cert.

### Option A — Download tarball directly (current workaround)
```bash
curl -sk "https://packages.idme.co/artifactory/api/npm/npm-virtual/fragno/-/fragno-0.0.7.tgz" \
  -o fragno.tgz
tar -xzf fragno.tgz
mv package/dist fragno
```

### Option B — Configure npm to trust the internal cert
```bash
# Add to ~/.npmrc
@idme:registry=https://packages.idme.co/artifactory/api/npm/npm-virtual/
strict-ssl=false          # or: cafile=/path/to/idme-ca.crt
```

### Required file order in HTML
```html
<!-- 1. Tokens first -->
<link rel="stylesheet" href="fragno/tokens-light.css">
<!-- 2. Component base styles -->
<link rel="stylesheet" href="fragno/fragno.css">
<!-- 3. Any custom / provisional styles -->
<link rel="stylesheet" href="styles.css">
<!-- 4. Fragno JS bundle last, as module -->
<script type="module" src="fragno/fragno.js"></script>
```

---

## 11. Complete Page Skeleton

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Page Title — ID.me Developer Portal</title>
  <link rel="preconnect" href="https://rsms.me">
  <link rel="stylesheet" href="https://rsms.me/inter/inter.css">
  <link rel="stylesheet" href="fragno/tokens-light.css">
  <link rel="stylesheet" href="fragno/fragno.css">
  <style>
    *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }
    body { font-family: Inter, system-ui, sans-serif;
           font-size: 14px; color: var(--color-gray-900);
           background: var(--color-gray-100); }

    .nova-page    { display: flex; height: 100vh; overflow: hidden; }
    .nova-sidebar { width: 240px; flex-shrink: 0; overflow-y: auto;
                    background: var(--color-gray-900); }
    .nova-main    { flex: 1; display: flex; flex-direction: column; overflow: hidden; }
    .nova-topbar  { height: 56px; display: flex; align-items: center;
                    padding: 0 var(--space-6); background: var(--color-brand-white);
                    border-bottom: var(--border-subtle); }
    .nova-content { flex: 1; overflow-y: auto; padding: var(--space-8); }
  </style>
  <script type="module" src="fragno/fragno.js"></script>
</head>
<body>
  <div class="nova-page">
    <aside class="nova-sidebar" aria-label="Main navigation">
      <!-- Sidebar nav -->
    </aside>

    <div class="nova-main">
      <header class="nova-topbar">
        <!-- Top nav -->
      </header>

      <main class="nova-content" id="main-content">
        <!-- Page body -->
      </main>
    </div>
  </div>
</body>
</html>
```

---

## 12. Event Wiring Cheat-Sheet

```js
// Button click
document.querySelector('fragno-button').addEventListener('fragno-button-click', () => { });

// Input value change
document.querySelector('fragno-input').addEventListener('fragno-input-change', (e) => {
  console.log(e.detail.value);
});

// Select change
document.querySelector('fragno-select').addEventListener('fragno-select-change', (e) => {
  console.log(e.detail.value);
});

// Tab switch
document.querySelector('fragno-tabs').addEventListener('fragno-tab-change', (e) => {
  console.log(e.detail.tabId);
});

// Modal open / close
const modal = document.getElementById('my-modal');
document.getElementById('open-btn').addEventListener('fragno-button-click', () => {
  modal.setAttribute('open', '');
});
modal.addEventListener('fragno-modal-close', () => {
  modal.removeAttribute('open');
});

// Card select toggle
document.querySelectorAll('fragno-card[selectable]').forEach(card => {
  card.addEventListener('fragno-card-select', (e) => {
    e.target.toggleAttribute('selected', e.detail.selected);
  });
});

// Alert dismiss
document.querySelector('fragno-alert').addEventListener('fragno-alert-dismiss', (e) => {
  e.target.remove();
});
```
