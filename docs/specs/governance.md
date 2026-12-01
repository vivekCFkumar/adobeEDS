# SAP Template Governance — AEM EDS

## Overview

SAP Template Governance defines how event page templates are built, maintained, and controlled within AEM Edge Delivery Services (EDS). It ensures all pages remain consistent with the SAP brand and UDEX design system, regardless of which team authors or develops them.

---

## Why Governance Matters

Without a governance model:
- Teams build inconsistent layouts using hardcoded values
- UDEX design tokens get bypassed (wrong colors, fonts, spacing)
- Block library grows with duplicate/non-compliant components
- Content authors break page structure unintentionally
- Brand reviews fail — rework cost increases

With governance:
- One source of truth for design (UDEX `sap_glow` tokens)
- Pre-approved block library teams pick from
- Locked page templates — authors fill content, not structure
- Faster page creation with zero design decisions needed

---

## Governance Layers

### 1. Design Token Governance
**Rule:** No hardcoded color, spacing, or typography values. All values must reference UDEX tokens.

| Allowed | Not Allowed |
|---|---|
| `var(--sapBrandColor)` | `#0070F2` |
| `var(--sapHighlightColor)` | `color: blue` |
| `var(--sapElement_LineHeight)` | `padding: 16px` |

Token source: `@udex/design-tokens/dist/themes/sap_glow/css_variables.css`

---

### 2. Block Library Governance
**Rule:** Only approved blocks from the SAP EDS block library may be used in templates.

**Approval process for a new block:**
1. Developer proposes block with design spec
2. Design team reviews against UDEX compliance
3. Accessibility review (WCAG 2.1 AA)
4. Tech lead approves PR
5. Block added to shared library

**Current approved blocks (example):**
- `masthead` — global header (UDEX `<udex-masthead-shell>`)
- `hero-banner` — page hero with CTA
- `event-card` — individual event tile
- `event-listing` — grid of event cards
- `footer` — global footer

---

### 3. Template Governance
**Rule:** Page structure is defined by templates. Authors configure content only — layout is not editable.

**Template types:**
| Template | Purpose | Locked elements |
|---|---|---|
| `event-detail` | Single event page | Hero, masthead, footer, section order |
| `event-listing` | Browse all events | Filter bar, card grid layout |
| `event-registration` | Registration form | Form structure, CTA placement |

---

### 4. Content Model Governance
**Rule:** Each block defines what authors can and cannot edit.

| Field type | Author can edit | Example |
|---|---|---|
| Content | Yes | Event title, date, description |
| Layout | No | Column count, section order |
| Branding | No | Colors, fonts, logo |
| Tokens | No | CSS variables |

---

### 5. Authoring Permissions
**Rule:** Role-based access controls what each user can create or modify.

| Role | Can do |
|---|---|
| Content Author | Edit text, images, dates within approved templates |
| Template Editor | Create pages from approved templates |
| Block Developer | Create/modify blocks (requires governance review) |
| Design Lead | Approve new tokens, block designs |
| Tech Lead | Approve PRs, deploy to production |

---

## Governance Workflow

```
[Design Team]          [Developer]           [Tech Lead]        [Author]
     │                     │                     │                  │
     ▼                     │                     │                  │
Define tokens in           │                     │                  │
UDEX / Figma               │                     │                  │
     │                     │                     │                  │
     ▼                     ▼                     │                  │
     └──── Token CSS ────► Build block           │                  │
                           using tokens          │                  │
                                │                │                  │
                                ▼                │                  │
                           Submit PR             │                  │
                                │                │                  │
                                └──────────────► Review &          │
                                                 approve PR        │
                                                      │            │
                                                      ▼            │
                                                 Block added       │
                                                 to library        │
                                                      │            │
                                                      └──────────► Author uses
                                                                   block to
                                                                   create pages
```

---

## UDEX Integration in EDS

### File structure
```
/styles/
  tokens.css          ← @udex/design-tokens sap_glow (do not edit)
  custom-tokens.css   ← SAP project overrides and extensions
  styles.css          ← Global styles using var(--sap*)

/blocks/              ← Governed block library
  masthead/
  hero-banner/
  event-card/
  event-listing/

/templates/           ← Locked page structures
  event-detail/
  event-listing/
```

### How tokens flow into blocks
```css
/* tokens.css — loaded from @udex package */
:root {
  --sapBrandColor: #0070F2;
  --sapHighlightColor: #0070F2;
  --sapBackgroundColor: #FFFFFF;
}

/* custom-tokens.css — project extensions */
:root {
  --dx-event-card-min-height: 320px;
  --dx-section-max-width: 1440px;
}

/* blocks/event-card/event-card.css — uses tokens */
.event-card {
  background: var(--sapBackgroundColor);
  border-color: var(--sapBrandColor);
  min-height: var(--dx-event-card-min-height);
}
```

---

## Governance Checklist (per block/template)

- [ ] All colors use `var(--sap*)` tokens — no hardcoded hex
- [ ] All spacing uses token values
- [ ] Typography uses UDEX font variables
- [ ] Block is responsive across all udexGrid breakpoints (XS/S/M/L/XL)
- [ ] Accessible — passes WCAG 2.1 AA
- [ ] RTL layout supported
- [ ] Reviewed and approved by design lead
- [ ] PR reviewed and merged by tech lead
- [ ] Documented in block library

---

## References

- UDEX Design Tokens: `@udex/design-tokens/dist/themes/sap_glow/css_variables.css`
- UDEX Web Components: `@udex/web-components/dist/`
- AEM EDS Docs: https://www.aem.live/docs/
- SAP Fiori Design Guidelines: https://experience.sap.com/fiori-design-web/
