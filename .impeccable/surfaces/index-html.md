---
version: 1
slug: "index-html"
primary_target: "index.html"
related_targets: []
---

# Portfolio home (index.html)

Mode: Persuade (a recruiter decides whether to open the resume and reach out). Build path: code-led (no image generation on this machine).

Audience and job: recruiters skimming for experience, dates and proof; action: open the resume, then contact. Constraints: owner pinned "modern glass", not flashy, skimmable, light and dark. Content is the resume plus open source; nothing invented.

## Direction contract

THESIS: Frosted panes laid over a slow, soft color field, used as a reading surface: the glass separates layers (sticky nav over scrolling content, ledgers over the field), never as stickers. Refuses the dev-portfolio default of a giant hero plus a grid of same-size project cards.

OWN-WORLD: Light: pale cool field (#eef0f7) with large, low-saturation violet, sky and mint washes; panes are milky white glass with a bright top edge and a soft offset shadow. Dark: deep ink field (#0b0e1a), the same washes dimmed; panes are smoked glass. Violet accent (#6d28d9 / #c4b5fd) for links and the one primary button. One grotesk (Schibsted Grotesk) for everything, tabular numerals for dates.

STORY: In one viewport the visitor reads who Havyn is, sees the experience ledger begin (Amazon Lab126, Kyocera, AutomatiqGPT with dates) and has the Resume button in reach in the nav and the intro. Scrolling, they skim open source, projects, leadership, education and skills, and end at contact.

FIRST VIEWPORT: Sticky glass nav (name, section links, theme toggle, Resume). Compact intro: name at display size, one line of role, a short paragraph, actions Resume (primary), GitHub, LinkedIn, Email. The Experience ledger pane starts within the fold on desktop: dates column left, role and company right.

FORM: Ledger panes (rows with a dates column) for experience, open source, projects and leadership. Signature interaction: a soft specular highlight that follows the pointer across a pane's glass; the field drifts very slowly. Both off under reduced motion. seed:69a1ddc234d485d9 (rolled after the build at review; the owner-pinned glass direction governs, per the brief-wins rule).

FINISH: unreviewed and undocumented is unfinished; this build ends with the finish review, the verdict, DESIGN.md, and every shipping raster carrying its provenance
