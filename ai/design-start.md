# Design Start with AI

## Inputs

- Approved Jira PRD or explicit approved product decisions
- Product Knowledge from the approved source
- Relevant Design System and Product Content guidance

## Source gate

For JobVision, load the smallest relevant domains from
<https://docs-jv.jvoffice.ir/> through a verified internal-browser path. For
Cando, load the smallest relevant domains from
<https://docs-cd.jvoffice.ir/> through a verified internal-browser path. Never
use this repository, the other product's canonical source, Figma, or observed
UI as canonical product truth.

## Repository retrieval

Use `manifest.generated.json` to retrieve only the smallest relevant set from:

```text
shared/design-system/
shared/content/
shared/product-standards/
```

For web work, use `shared/design-system/accessibility/router.md` to load the
smallest sufficient accessibility subset. Use the owning live source for exact
Figma or runtime facts.

### Cando ATS Agent design exploration

For Cando assistant/Agent design, review, conversation UI, visual identity,
entry points, header, history, composer, or suggested prompts, additionally read
[ATS Agent — Design Guidelines](../docs/design-exploration/cando/ats-agent-design-guidelines.md).
It is a product-scoped design decision log outside the shared standards manifest,
not canonical Product Knowledge or released Karbon guidance. Respect the status
of each decision; do not promote proposals or infer product behavior from it.

## Process

1. Summarize the user goal and source-backed product context.
2. Separate current behavior, intended change, PRD requirements, evidence,
   unknowns, and recommendations.
3. Identify relevant components, patterns, accessibility rules, and content
   contracts.
4. Flag blocking Product Knowledge or PRD gaps before committing to UI behavior.
5. Produce the requested flow, IA, screen inventory, state matrix, wireframe,
   component mapping, or copy draft.
6. Treat the result as a review draft, not an approved product decision.
7. Link the Product Knowledge pages and repository guidance used.
