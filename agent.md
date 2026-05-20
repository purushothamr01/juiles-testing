# Bloomeor Website - Agent Documentation

## Project Overview
**Bloomeor** is an India-built software, retail intelligence, and security brand. The website presents Bloomeor as a premium operating layer for businesses that need sovereign POS systems, bespoke web/software engineering, and practical cybersecurity support.

The current site direction is professional, high-trust, and product-led: polished enough for enterprise buyers, but direct enough for founders and local businesses.

## Technical Stack
- **Core:** HTML5 and vanilla JavaScript.
- **Styling:** Custom CSS architecture.
  - `main/assets/css/design-system.css`: Global tokens, typography, layout utilities, buttons, cards, theme variables.
  - `main/assets/css/page-styles.css`: Shared page components, header, footer, mobile navigation, newsletter, theme toggle, and legacy page styles.
  - `main/assets/css/modern-enterprise.css`: Enterprise visual system, footer, dashboard/product sections, and premium layout utilities.
  - `main/assets/css/bloomeor-neural-contrast.css`: Theme and contrast refinements.
  - Page-level `<style>` blocks: Used where individual pages need unique presentation.
- **Icons:** Font Awesome 6.5.1 plus inline SVG where appropriate.
- **Typography:** Google Fonts (`Inter`, `Outfit`).
- **Theme:** Light/dark mode via `[data-theme]` on `<html>`, persisted in localStorage.

## Directory Structure
- `index.html`: Main landing page entry point.
- `agent.md`: Current project handoff and implementation notes.
- `main/Web/`: Secondary pages including About, Careers, POS, security, contact, auth, legal, and service pages.
- `main/assets/css/`: Shared stylesheet repository.
- `main/images/`: Brand assets, 3D visuals, hero art, backgrounds, and product screenshots.

## Design Identity
- **Professional and premium:** Strong whitespace, crisp hierarchy, rounded-but-controlled UI, and polished visual assets.
- **Product-led storytelling:** Prefer real dashboard/product visuals over generic decoration.
- **Operational clarity:** Messaging should describe what Bloomeor helps users do: sell, serve, measure, secure, and scale.
- **Theme-aware implementation:** Avoid hardcoded colors where existing tokens can do the job. Test light and dark readability when changing shared components.
- **Mobile-first discipline:** Pages must avoid horizontal overflow, stacked card clutter, and text that overflows controls.

## Core Offering Pillars
1. **Sovereign POS:** Billing, inventory, kitchen/order flows, customer history, staff workflows, reports, and retail compliance.
2. **Bespoke Web Engineering:** Websites, dashboards, internal tools, and automation tailored to business workflows.
3. **Security & Trust:** Security audits, monitoring, remediation, compliance guidance, and founder-friendly reporting.
4. **Bloomi AI / Intelligence Layer:** Predictive analytics and operational signals for inventory, fraud, and customer behavior.

## Shared Implementation Notes
- The floating island header is shared across pages through page markup and `page-styles.css`.
- The professional footer and newsletter section are shared with classes from `modern-enterprise.css` and `page-styles.css`.
- Mobile navigation uses `#mobileMenuToggle`, `#mobileNav`, and `#mobileCloseBtn`.
- Theme controls use `#themeToggle` and `#mobileThemeToggle`.
- Back-to-top behavior uses `#backToTop`.
- Scroll reveal logic currently observes common card/stat/milestone/footer elements.

## About Page Redesign (v4.0 Update)
File: `main/Web/about.html`

The About page was redesigned from an older founder-security page into a full professional company/studio profile.

### New Visible Structure
- Premium hero positioning Bloomeor as a sovereign software and security studio.
- Command-panel style visual summary for POS, Web, and Security.
- Point-of-view section explaining workflow-first engineering, customer ownership, and practical security.
- Studio services section for POS, bespoke engineering, and zero-trust/security work.
- Journey timeline covering 2023 through 2026.
- Founder-led section featuring Purushotham.R and security-first engineering positioning.
- Metrics strip with concrete operating signals.
- Final CTA for demo/WhatsApp contact.

### Asset Usage
- `main/images/hero/ai-touch.png`: Hero background visual.
- `main/images/screenshots/pos-terminal.png`: POS service card.
- `main/images/backgrounds/retail_pos_workflow_engine.png`: Engineering service card.
- `main/images/screenshots/dashboard.png`: Security service card.
- `main/images/3D/Hero2.png`: Founder visual panel.
- `main/images/backgrounds/cs.png`: Final CTA background.

### Compatibility Notes
- Existing header, footer, newsletter, mobile nav, theme toggle, and back-to-top scripts were preserved.
- The previous About content remains in the file as `#legacy-about-content` with `hidden` and `aria-hidden="true"` so it does not render or affect accessibility.
- New page CSS is marked under `ABOUT REDESIGN V3`.
- Added overflow guards to prevent mobile horizontal scrolling from decorative/nav elements.
- SEO title and meta copy were updated to match the broader Bloomeor positioning.

### Verification
- Local preview URL used: `http://127.0.0.1:4173/main/Web/about.html`.
- Checks completed:
  - Page returns HTTP 200.
  - No broken images detected.
  - Exactly one visible `<main>` renders.
  - Legacy About content is hidden.
  - Desktop horizontal overflow is false.
  - Mobile horizontal overflow at 390px width is false.
  - Mobile menu opens and locks body scroll correctly.

## About Page Polish (v4.1 Update)
File: `main/Web/about.html`

The About page received an additional professional polish pass focused on the timeline, founder profile, and footer.

### Updated Sections
- **Journey timeline:** Rebuilt the visual treatment so each milestone reads as an independent professional card with step number, year badge, cleaner spacing, hover depth, and no inherited sideways text squeeze from legacy `.milestone-item` styles.
- **Founder profile:** Upgraded the founder panel with a stronger media card, founder desk label, proof tiles, founder-led delivery note, and a primary portfolio CTA.
- **Footer:** Added a new active `.footer-pro` footer with a cleaner newsletter panel, structured link columns, social buttons, status indicator, and bottom legal/theme row.

### Compatibility Notes
- The legacy footer remains in the file as a hidden retired block so existing markup is preserved, but it no longer renders.
- Active footer IDs are unique: `#newsletterForm`, `#newsletterBtn`, `#newsletter-email`, and `#themeToggle`.
- Hidden legacy footer IDs were renamed to avoid duplicate active IDs.
- Metric cells are forced visible because the global scroll reveal script targets `.stat-card` elements.

### Verification
- Page returns HTTP 200 from the local preview server.
- No broken images detected.
- Exactly one visible `<main>` and one visible `<footer>` render.
- Exactly one active newsletter form and one active theme toggle exist.
- Desktop horizontal overflow is false.
- Mobile horizontal overflow at 390px width is false.

## Careers & Talent Infrastructure (v3.0 Update)
- Careers platform uses `main/Web/careers.html` and supporting CSS.
- Includes a high-conversion careers experience for direct recruitment.
- Dual-pathway application architecture:
  - Custom resume uploader path.
  - Google Forms routing with prefilled query parameters.
  - Direct apply path.
- Includes SEO, Open Graph, Twitter cards, robots directives, local organization metadata, breadcrumbs, and JobPosting schema.
- Mobile layout was tuned for compact screens and reorganized around portrait, stats, description, CTAs, and subscription form.

## Maintenance Guidance
- Prefer scoped page-level CSS for page-specific redesigns.
- Avoid modifying shared CSS unless the change is intended across the whole site.
- Keep visual assets real and relevant to the page subject.
- After frontend edits, verify:
  - Desktop layout.
  - Mobile layout around 390px width.
  - No broken images.
  - No horizontal overflow.
  - Header, mobile menu, theme toggle, newsletter, and back-to-top still work.

---
*Last updated: 2026-05-20 | About Timeline, Founder Panel, Footer Pro Redesign, and Responsive QA Completed*
