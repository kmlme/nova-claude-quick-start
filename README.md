# NOVA + Claude Code Quick Start

Drop `CLAUDE.md` in any folder to give Claude Code full knowledge of ID.me's
NOVA design system and Fragno Web Components.

## What's included

- **Color tokens** — brand forest/sage palette, full neutral scale, semantic error/success/warning/info
- **Typography** — Inter font, 12-step type scale
- **Spacing** — 8-pt grid with named tokens
- **Border, radius & shadow** — full token reference
- **Fragno components (stable)** — Button, Input, Select, Badge, Alert, Modal, Tabs, Card, Checkbox, Radio, Toggle, Tooltip, Spinner, Skeleton, Avatar, Divider
- **Provisional components** — DataTable, StatusBadge, EmptyState, Wizard
- **Layout conventions** — page shell, card grid, form layout
- **Build rules** — do's and don'ts
- **Accessibility baseline**
- **Local dev setup** — tarball workaround + npm config
- **Event wiring cheat-sheet** — all `fragno-*` custom events

## Quick Start

1. Copy `CLAUDE.md` from this repo into your working folder
2. Run `claude` in that folder
3. Claude Code will automatically pick up the NOVA context

## Usage

Once `CLAUDE.md` is in your project folder, you can prompt Claude naturally:

```
Create a policy card grid with a "Create policy" button using Fragno components
```

```
Add an empty state for when the communities list is empty
```

```
Wire up the filter tabs to show/hide card sections
```

Claude will use NOVA tokens and Fragno components automatically.

## Local Fragno Setup

Fragno lives on an internal Artifactory registry. See Section 10 of `CLAUDE.md`
for the tarball download workaround and npm cert config.

## Documentation

- [Quick Start Guide](https://idmeinc.atlassian.net/wiki/spaces/EN/pages/4457726026)
- [Complete Setup Guide](https://idmeinc.atlassian.net/wiki/spaces/EN/pages/4457300095)
- [NOVA Integration Guide](https://idmeinc.atlassian.net/wiki/spaces/EN/pages/4457005085)
