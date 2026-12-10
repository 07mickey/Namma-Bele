# UX and Design Quality Standard

The interface must feel like a trustworthy agricultural service, not a generic admin template. The intended direction is a calm, practical, farmer-first experience with a strong connection to land, soil, crops and real laboratory work.

## 1. Design philosophy

Use the product direction sometimes described as **Living Soil Journal**: the platform should help a farmer understand the story of a plot and its soil-testing service over time.

That does not mean adding decorative timelines or cards everywhere. The design must prioritize:
- Clear next actions.
- Understandable service status.
- Trustworthy soil measurements and units.
- Practical task completion on mobile.
- Consistent patterns across farmer and staff workspaces.
- Real agricultural context and useful imagery where it improves understanding.

Farmer-facing pages and operational staff pages have different needs. The farmer experience should be calm, explanatory and low-friction. Staff workspaces should emphasize queues, assignment, filters, data-entry accuracy and traceability.

## 2. Brand foundation

The existing brand refinement report defines a palette drawn from the Namma Bele identity:

| Token concept | Reference color | Intended use |
|---|---|---|
| Deep Loam Brown | #3C2115 | Primary identity, high-emphasis text and primary actions. |
| Warm Terracotta | #AF7137 | Secondary accents and supporting emphasis. |
| Sprout Leaf Green | #6B8A28 | Positive/selected states and agricultural accent. |
| Loam Canvas Cream | #FDF9F2 | Warm page canvas. |
| Soft Loam Stone | #E6E2D9 | Borders and neutral surfaces. |
| Deep Loam Text | #2B1D16 | Main body text. |
| Warm Muted Soil | #6B5B52 | Secondary text when contrast remains sufficient. |

These are reference design values, not proof that every active stylesheet currently uses them consistently. The prior UX audit recorded token fragmentation and inline hardcoded colors. Before changing the design system, inspect all active CSS, templates and rendered views, then consolidate tokens deliberately.

Do not invent a second unrelated palette or change brand colors in isolated components.

## 3. Farmer experience requirements

- Use familiar language and explain laboratory or administrative terms.
- Keep the primary action obvious on every important page.
- Break complex forms into understandable sections.
- Ask only for information required at that step.
- Reuse verified farm/plot data rather than forcing repeated typing.
- Explain why a field is needed when the reason is not obvious.
- Show date and time in a clear local format.
- Give immediate, specific validation feedback without losing entered data.
- Display appointment, field visit, sample, assay, report and dispatch states separately where necessary.
- Explain what happens next and whether the farmer must take action.
- Provide useful empty states and recovery paths.
- Make report access and download obvious after a report is actually available.

Never display a fake ETA, fake lab result, fake farmer count, fake field-worker activity or fictitious delivery event.

## 4. Staff experience requirements

### Operator and administrator
Prioritize fast farmer search, duplicate prevention, readable queues, appointment review, assignment, clear confirmation and audit visibility.

### Field worker
Assume the user may be outdoors using a phone. Use large touch targets, readable labels, minimal typing, clear assignment details and safe save/retry behavior. Do not expose unnecessary personal or delivery information.

### Laboratory
Use precise labels and units next to every measurement. Prevent accidental overwrite of authorized assays. Make submission and independent authorization visibly different actions.

### Advisor
Keep farmer questions, context, conversation history and advisor responses easy to distinguish. Make it clear which advice was supplied by a human advisor.

## 5. Responsive behavior

Treat 360 CSS pixels as the minimum supported viewport for essential farmer tasks. Verify at practical narrow-phone, standard-phone, tablet, laptop and desktop widths.

Requirements:
- No clipped navigation or inaccessible controls.
- No page-wide horizontal scrolling for ordinary forms or core dashboards.
- Tables may use a deliberate scroll container or responsive row/card alternative.
- Forms stack logically on narrow screens.
- Status timelines remain readable and markers remain aligned.
- Buttons and touch targets are comfortably operable.
- Important text does not depend on hover.
- Modals fit within the viewport and support keyboard operation.

A page is not responsive merely because it has a media query.

## 6. Accessibility baseline

Target WCAG 2.2 AA as the design and testing goal; do not claim conformance without an accessibility audit.

Required practices:
- Semantic landmarks and headings in logical order.
- Labels programmatically associated with fields.
- Keyboard access for every interactive control.
- Visible focus indicators.
- Sufficient text and component contrast.
- Status not communicated by color alone.
- Useful alt text for meaningful images; empty alt for decorative images.
- Accessible error messages and field-level validation.
- Dialog focus handling and escape behavior.
- Reduced-motion support for non-essential animation.
- Avoid tiny type and dense low-contrast metadata.

## 7. Language and localization

The data model includes a preferred-language field and the product is intended for a Karnataka farmer context. The current degree of end-to-end Kannada/English translation must be verified across all active pages.

Rules:
- Do not show a language selector that changes only some labels while leaving the rest inconsistent.
- Keep translation strings centralized where the current architecture supports it.
- Preserve names, phone numbers, units and domain values accurately.
- Do not use machine-translated agricultural instructions as authoritative advice without human review.
- Test the full journey in each language claimed as supported.

## 8. Visual craft expectations

A high-quality page needs:
- A clear visual hierarchy and deliberate grid.
- Consistent type scale, spacing, borders, radius and elevation.
- A small, coherent set of reusable components.
- Strong content density without clutter.
- Realistic data lengths and edge cases.
- Distinct hover, focus, active, disabled, loading, error and success states.
- Subtle motion that reinforces cause and effect.
- Appropriate imagery, not random stock photos.

Avoid:
- Generic AI-generated dashboard layouts.
- Excessive gradients, glass effects, shadows or floating cards.
- Pill-shaped controls everywhere.
- Decorative charts without a real decision purpose.
- Fake metrics, testimonials, reviews or notifications.
- Emoji as a replacement for proper interface icons.
- Unnecessary 3D/WebGL or animation dependencies.
- Huge hero sections that bury the service action.
- Placeholder copy that ships to users.

## 9. UI acceptance evidence

For each redesigned major journey, provide:
- Screenshot at a narrow mobile viewport.
- Screenshot at desktop width.
- Evidence for loading, empty, error and success states where applicable.
- Keyboard/focus check for primary interactions.
- Confirmation that all visible controls connect to real functionality.
- Confirmation that the design uses shared tokens and components rather than one-off styling.

Visual polish must not conceal missing backend behavior or security defects.
