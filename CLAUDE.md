# NOVA Design System — Claude Code Context

> Drop this file in any folder. Claude Code reads it automatically and knows how to build with NOVA + Fragno.

---

## ⚠️ Important: Brand Assets & Logos

**DO NOT attempt to recreate or draw ID.me logos.** Claude cannot accurately reproduce trademarked logos.

Instead:
1. **Tell the user** to download official assets from: https://docs.id.me/brand-assets/brand-assets/brand-guidelines
2. **Use placeholder text** like `[ID.me Logo Here]` in documents
3. **Reference the official files** — they are SVG format:
   - Logo Navy: `idme-logo-navy.svg` (color: #172F55)
   - Logo White: `idme-logo-white.svg` (color: #FFFFFF)
   - Sign-in Button: `sign-in-button-green.svg`
   - Verify Button: `verify-with-idme-green.svg`

**Brand Colors:**
| Name | Hex | Use |
|------|-----|-----|
| Navy | #172F55 | Logo, headers |
| White | #FFFFFF | Logo on dark bg |
| Green | #2D8633 | Buttons, CTAs |

---

## ⚠️ Fragno Status (React vs Web Components)

**Current State (March 2026):**
- ✅ **Fragno Web Components** — Production-ready for Rails, vanilla HTML
- 🚧 **Fragno React package** — Work in progress, not yet on npm

**What this means for Next.js/React projects:**
- `npm install @idme/fragno` will **NOT work** (404 error)
- Build **provisional components** using NOVA tokens directly
- Track as "provisional" — migrate when Fragno React ships

**For Web Components (Rails, vanilla HTML):**
```html
<script src="[CDN URL from Fragno team]"></script>
<frg-button variant="primary">Click me</frg-button>
```

**For React/Next.js (build provisional):**
```tsx
// Build your own using NOVA tokens
const Button = ({ variant, children }) => (
  <button className={`bg-nova-forest text-white px-4 py-2 rounded-md`}>
    {children}
  </button>
);
```

---

## Design Tokens (Use These Exact Values)

### Colors
| Token | Value | Use For |
|-------|-------|---------|
| `--nova-forest` | #1B4332 | Primary buttons, links, focus states |
| `--nova-sage` | #D6E8DD | Backgrounds, accents, hover states |
| `--nova-neutral-100` | #F5F5F5 | Page backgrounds |
| `--nova-neutral-200` | #E5E7EB | Borders, dividers |
| `--nova-neutral-900` | #111827 | Primary text |
| `--nova-neutral-600` | #4B5563 | Secondary text |
| `--nova-error` | #DC2626 | Error states, destructive actions |
| `--nova-success` | #16A34A | Success states, confirmations |
| `--nova-warning` | #F59E0B | Warning states, alerts |

### Typography
- **Font Family**: Inter (fallback: system-ui, sans-serif)
- **Heading 1**: 56px / Bold / -0.02em tracking
- **Heading 2**: 36px / Semibold
- **Heading 3**: 24px / Semibold
- **Body**: 16px / Regular / 1.5 line-height
- **Small**: 14px / Regular
- **Caption**: 12px / Medium

### Spacing (8pt Grid)
| Token | Value |
|-------|-------|
| `--space-1` | 4px |
| `--space-2` | 8px |
| `--space-3` | 12px |
| `--space-4` | 16px |
| `--space-6` | 24px |
| `--space-8` | 32px |
| `--space-12` | 48px |
| `--space-16` | 64px |
| `--space-24` | 96px |

### Border Radius
- **Small**: 4px (inputs, badges)
- **Medium**: 8px (cards, buttons)
- **Large**: 12px (modals, panels)
- **Full**: 9999px (pills, avatars)

---

## Component Patterns

### For React/Next.js Projects (Build These)

Since Fragno React isn't available yet, build provisional components:

| Component | Build Using | Notes |
|-----------|-------------|-------|
| `Button` | NOVA tokens + Tailwind | Variants: primary, secondary, tertiary, destructive |
| `Input` | NOVA tokens + Tailwind | Include focus ring, error state |
| `Card` | NOVA tokens + Tailwind | With CardHeader, CardContent, CardFooter |
| `Badge` | NOVA tokens + Tailwind | Status indicators |
| `Alert` | NOVA tokens + Tailwind | Info, warning, error, success |
| `Dialog` | Radix UI + NOVA tokens | For modals |
| `Tabs` | Radix UI + NOVA tokens | TabsList, TabsTrigger, TabsContent |

### For Rails/HTML Projects (Use Fragno)

Fragno Web Components work now:
```html
<frg-button variant="primary">Submit</frg-button>
<frg-input label="Email" type="email"></frg-input>
<frg-card>
  <frg-card-header>Title</frg-card-header>
  <frg-card-content>Content here</frg-card-content>
</frg-card>
```

---

## Build Rules

### Always Do
- ✅ Use NOVA color tokens (never hardcode hex values)
- ✅ Use Inter font at NOVA scale
- ✅ Follow 8pt grid for all spacing
- ✅ Include hover, focus, and disabled states
- ✅ Add visible focus rings for accessibility
- ✅ Make it responsive (mobile breakpoint: 375px)
- ✅ Use official brand assets from docs.id.me (don't recreate logos)

### Never Do
- ❌ Don't hardcode colors — use tokens
- ❌ Don't use custom fonts — use Inter
- ❌ Don't ignore spacing grid — use multiples of 8
- ❌ Don't skip focus states — required for a11y
- ❌ Don't recreate ID.me logos — use official SVGs
- ❌ Don't try `npm install @idme/fragno` in React (not available yet)

---

## Quick Reference

### Button Example (Provisional for React)
```tsx
// Provisional button using NOVA tokens
interface ButtonProps {
  variant?: 'primary' | 'secondary' | 'tertiary' | 'destructive';
  children: React.ReactNode;
  onClick?: () => void;
}

export const Button = ({ variant = 'primary', children, onClick }: ButtonProps) => {
  const variants = {
    primary: 'bg-nova-forest text-white hover:bg-nova-forest/90',
    secondary: 'bg-nova-sage text-nova-forest hover:bg-nova-sage/90',
    tertiary: 'bg-transparent border border-nova-neutral-200 text-nova-neutral-600 hover:bg-nova-neutral-100',
    destructive: 'bg-nova-error text-white hover:bg-nova-error/90',
  };
  
  return (
    <button 
      className={`px-4 py-2 rounded-md font-medium transition-colors focus:outline-none focus:ring-2 focus:ring-nova-forest focus:ring-offset-2 ${variants[variant]}`}
      onClick={onClick}
    >
      {children}
    </button>
  );
};
```

### Color Usage Example
```tsx
// ✅ Correct — using tokens
className="bg-nova-forest text-white"
className="text-nova-neutral-900"
className="border-nova-neutral-200"

// ❌ Wrong — hardcoded
className="bg-[#1B4332]"
style={{ color: '#111827' }}
```

### Spacing Example
```tsx
// ✅ Correct — 8pt grid
className="p-4"      // 16px
className="gap-6"    // 24px
className="mt-8"     // 32px

// ❌ Wrong — arbitrary values
className="p-[13px]"
className="gap-[22px]"
```

---

## Figma Files

| File | Purpose | Link |
|------|---------|------|
| Foundations | Tokens | [Open](https://www.figma.com/design/atdfIGCh359qtRfOsp0PJ9) |
| Web | Components | [Open](https://www.figma.com/design/QQ7oqsQdNUUsW88EqJHWAB) |
| Native | Mobile | [Open](https://www.figma.com/design/LnZOKDUzd83SZFqWPbRISR) |

---

## Resources

- **Brand Assets**: https://docs.id.me/brand-assets/brand-assets/brand-guidelines
- **Fragno Storybook**: [fragno.idme.cc](https://fragno.idme.cc)
- **NOVA Integration Guide**: [Confluence](https://idmeinc.atlassian.net/wiki/spaces/EN/pages/4457005085)
- **Quick Start**: [Confluence](https://idmeinc.atlassian.net/wiki/spaces/EN/pages/4457726026)

---

## Need Help?

- **Kim Manalo** — Claude Code setup, Developer Portal
- **Alexandre Coelho** — NOVA design system, Figma
- **Fragno/UI Foundations Team** — Component questions