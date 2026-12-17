# ATS Agent — Design Guidelines

**Scope:** Cando ATS design exploration  
**Status:** Working design decision log (not a released Karbon standard)  
**Updated:** 2026-12-17

## Authority and retrieval

Read this document before designing or reviewing the Cando assistant, including its entry points, header, conversation, composer, history, suggested prompts, automation touchpoints and visual identity. Apply the relevant shared Content System and Karbon guidance as well. This records design directions and evidence from owner-led exploration; it does not establish product behavior, permissions, execution consequences, or feature availability. Verify those at https://docs-cd.jvoffice.ir/ and in approved requirements. When inaccessible, keep the limitation explicit. Do not use this file as a fallback for canonical Product Knowledge.

Evidence: [ATS Agent Figma](https://www.figma.com/design/n9kbjrJu3qC0kgOQmRu4LF/-ATS--Agent), [AI identifier exploration](https://www.figma.com/design/n9kbjrJu3qC0kgOQmRu4LF/-ATS--Agent?node-id=12076-10356), and the design exploration discussions. Figma is visual evidence, not product authority. Newer explicitly approved design decisions supersede older explorations.

Status vocabulary: **Agreed** = owner-confirmed design direction; **Working selection** = current provisional choice; **Proposal** = not approved; **Open** = requires decision or validation; **Archived** = retained evidence, not the active direction.

## Identity and language

- **Agreed:** No independent proper name or sub-brand for the assistant. Use a functional label «دستیار» where identification is needed; «دستیار هوش مصنوعی» is a descriptive label for introduction/help where clarification is needed. Do not automatically prefix all touchpoints with «دستیار کندو».
- **Agreed:** Let the task or conversation name carry the UI. New conversation header: «گفت‌وگوی جدید»; existing conversation: its title; history: «گفت‌وگوها». Name operational actions by their actual purpose. Sender label is needed only when disambiguation warrants it.
- **Agreed:** Keep Persian UI RTL; handle mixed-direction content in accordance with Karbon and Content System. No independent assistant tone has been approved; use the existing Content System, and distinguish conversation copy from functional UI copy.

## Visual identifier

**Working selection: F02 — Soft Fold / Pure Magic.** A solid regular hexagon suggests Cando's geometry and an isometric cube; depth is conveyed by three softly transitioning illuminated facets, without an outline, internal cut, added Spark, explicit facet strokes, or gradient-dependent changes to the silhouette. Do not make a separate sub-brand or mascot.

- Magic is the fixed default identity treatment, not an arbitrary foreground color. Use the same geometry for light/dark and inverse surfaces.
- Do not add Cando yellow (#FFC400) to the primary identifier. The yellow + Magic exploration is archived; yellow in larger promotional illustrations is only a possibility, not a design rule.
- Treat F02 as an identity asset, not a normal recolorable icon. Grayscale is an exceptional fallback, not the routine alternate appearance. Avoid conflating grayscale with enabled/disabled semantics.
- Proposed touchpoints for the identity asset: assistant entry, conversation header where needed, welcome state, assistant avatar when disambiguation is useful, processing state, history where an identifier is useful. Evaluate small sizes in actual context; do not add redundant marks everywhere.
- **Alternative:** conventional Spark remains available if recognition or small-size tests favor it. Agent identity versus generic AI utility icon is a proposed distinction, not an adopted cross-product standard.
- **Archived:** symmetric/asymmetric Asterisk (snowflake/Claude resemblance); H10 selected exploration [Figma](https://www.figma.com/design/n9kbjrJu3qC0kgOQmRu4LF/-ATS--Agent?node-id=12082-14135); cube cuts and yellow/Magic variants. Do not treat these as current selections.

### F02 working visual reference

The latest pure Magic study uses an 80 × 80 coordinate system, outer path `M40 5 L70.31 22.5 V57.5 L40 75 L9.69 57.5 V22.5Z`, a central gradient color #923BD9, top highlight #D3A5F8, left endpoint #7927BD and right shadow #430487; gradient rays originate at (40,40) and end at (40,5), (9.69,57.5), (70.31,57.5). Soft facet boundary blur is 2 units at this reference size. These are exploration values, not final tokens. Match the existing shape and light direction when continuing exploration; do not publish these colors as Karbon tokens without review.

### Dark and inverse (proposals)

Dark mode is not the same as negative appearance. Try original Magic first on dark surfaces; adjust lightness only when actual contrast warrants it. N02 Luminous Magic (center #B77AEE, top #EBD7FF, left #A15DE3, right #7534B8) is a dark-surface candidate. N04 Silver (center #DDDDDD, top #FFFFFF, left #C0C0C0, right #858585) is a proposed negative candidate for colored/dark surfaces. Preserve perceived volume and light direction; do not invert the color stops mechanically or flatten to solid white unless required by the medium. Neither N02 nor N04 has been confirmed. Validate actual contrast and distinguish inverse appearance from disabled state. Test at 16, 18, 20, 24, 32 and 40 px in context.

Motion proposals: stable silhouette, animate light or facet illumination while processing; no perpetual decorative animation or rotation by default. Respect reduced-motion preferences; provide a static equivalent. Motion timings and behavior are open.

## Interaction and conversation

Prior exploration evidence (do not infer product capability):
- [Floating chat](https://www.figma.com/design/n9kbjrJu3qC0kgOQmRu4LF/-ATS--Agent?node-id=12011-3976), [side panel](https://www.figma.com/design/n9kbjrJu3qC0kgOQmRu4LF/-ATS--Agent?node-id=12011-4328), [history](https://www.figma.com/design/n9kbjrJu3qC0kgOQmRu4LF/-ATS--Agent?node-id=12011-4620).
- Working header direction: RTL, keep new-conversation action on the left to accommodate long titles; use a dedicated header pattern rather than styling the whole header as a Button. Explore minimize for floating mode and hide for side panel; final sizing, typography, exact control set and behavior remain open.
- [Composer exploration](https://www.figma.com/design/n9kbjrJu3qC0kgOQmRu4LF/-ATS--Agent?node-id=12039-2959), [minimal variant](https://www.figma.com/design/n9kbjrJu3qC0kgOQmRu4LF/-ATS--Agent?node-id=12039-2959), [conversation exploration](https://www.figma.com/design/n9kbjrJu3qC0kgOQmRu4LF/-ATS--Agent?node-id=12049-6842), [message display models](https://www.figma.com/design/n9kbjrJu3qC0kgOQmRu4LF/-ATS--Agent?node-id=12046-3743).
- Composer and Conversation Message belong to reusable Karbon component work, not a one-off ATS component. Explore human conversations, notes, and AI messages. Composer is not a standard Text Field; working requirements include attachments, reply/quote, minimal optional context, submit and stop/cancel, and access to history where relevant. Final properties and behavior must come from the owning component contracts and approved product requirements.
- Suggested prompts: use RTL presentation and task-oriented labels. An agreed direction in earlier exploration is to treat the prompt presentation as a dedicated component set; exact content rules, count, placement, and states need the owning component/design evidence. Do not infer an approved list of executable tasks from examples.

## Open items and review gates

1. Preserve the F02 selected artwork in Figma; optical sizing, final gradient stops, token mapping, and editable asset construction remain open.
2. Validate F02 vs Spark at real entry points, especially recognizability without a label, 16/18 px rendering, dark and inverse contrast, and consistency with other AI touchpoints.
3. Confirm N02/N04 or a smaller appearance set; finalize reduced-motion and processing treatments.
4. Complete header, prompts, composer and message contracts in their owning design work; verify actual product behavior and action availability from canonical Cando sources.
5. Generalize only reviewed cross-product principles into Karbon or the Content System. Do not promote a product-specific identifier or tentative proposal into shared standards automatically.

## Maintenance

Record new design decisions here with their status, scope, date and evidence. Update the owning Karbon/Content documents only for approved reusable contracts. Product behavior changes must go to the canonical product source and approved requirements. Avoid duplicating those contracts here.
