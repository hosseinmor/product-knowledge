# ATS Agent — Design Guidelines

**Continuation checkpoint (2026-12-19):** Start with [ATS Agent living exploration](ats-agent/README.md). Its newer decisions supersede older header and interaction directions below; retain this file for detailed identity and response-content reference.

**Scope:** Cando ATS design exploration  
**Status:** Working design decision log (not a released Karbon standard)  
**Updated:** 2026-12-18

## Authority and retrieval

Read this document before designing or reviewing the Cando assistant, including its entry points, header, conversation, composer, history, suggested prompts, automation touchpoints and visual identity. Apply the relevant shared Content System and Karbon guidance as well. This records design directions and evidence from owner-led exploration; it does not establish product behavior, permissions, execution consequences, or feature availability. Verify those at https://docs-cd.jvoffice.ir/ and in approved requirements. When inaccessible, keep the limitation explicit. Do not use this file as a fallback for canonical Product Knowledge.

Evidence: [ATS Agent Figma](https://www.figma.com/design/n9kbjrJu3qC0kgOQmRu4LF/-ATS--Agent), [AI identifier exploration](https://www.figma.com/design/n9kbjrJu3qC0kgOQmRu4LF/-ATS--Agent?node-id=12076-10356), and the design exploration discussions. Figma is visual evidence, not product authority. Newer explicitly approved design decisions supersede older explorations.

Status vocabulary: **Agreed** = owner-confirmed design direction; **Working selection** = current provisional choice; **Proposal** = not approved; **Open** = requires decision or validation; **Archived** = retained evidence, not the active direction.

## Identity and language

- **Agreed:** No independent proper name or sub-brand for the assistant. Use a functional label «دستیار» where identification is needed; «دستیار هوش مصنوعی» is a descriptive label for introduction/help where clarification is needed. Do not automatically prefix all touchpoints with «دستیار کندو».
- **Agreed:** Let the task or conversation name carry the UI. New conversation header: «گفت‌وگوی جدید»; existing conversation: its title; history: «گفت‌وگوها». Name operational actions by their actual purpose. Sender label is needed only when disambiguation warrants it.
- **Agreed:** Keep Persian UI RTL; handle mixed-direction content in accordance with Karbon and Content System. No independent assistant tone has been approved; use the existing Content System, and distinguish conversation copy from functional UI copy.

## Visual identifier

Current release uses native AI Spark and Bolt workspace icons; all F02 geometry, gradient, dark/inverse and optical-size notes below are historical research, not implementation requirements.

**Archived research (not current release): F02 — Soft Fold / Pure Magic.** A solid regular hexagon suggests Cando's geometry and an isometric cube; depth is conveyed by three softly transitioning illuminated facets, without an outline, internal cut, added Spark, explicit facet strokes, or gradient-dependent changes to the silhouette. Do not make a separate sub-brand or mascot.

- Magic is the fixed default identity treatment, not an arbitrary foreground color. Use the same geometry for light/dark and inverse surfaces.
- Do not add Cando yellow (#FFC400) to the primary identifier. The yellow + Magic exploration is archived; yellow in larger promotional illustrations is only a possibility, not a design rule.
- Treat F02 as an identity asset, not a normal recolorable icon. Grayscale is an exceptional fallback, not the routine alternate appearance. Avoid conflating grayscale with enabled/disabled semantics.
- Proposed touchpoints for the identity asset: assistant entry, conversation header where needed, welcome state, assistant avatar when disambiguation is useful, processing state, history where an identifier is useful. Evaluate small sizes in actual context; do not add redundant marks everywhere.
- **Current release:** conventional AI Spark is selected; F02 remains deferred. Historical alternative rationale: Spark remains available if recognition or small-size tests favor it. Agent identity versus generic AI utility icon is a proposed distinction, not an adopted cross-product standard.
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

## Response content — 2026-12-18

**Agreed design direction:** Default to prose; use structured UI only when it improves comprehension, comparison, navigation or action. Compose independent blocks inside the native Conversation Message content slot, without an enclosing response card. [Figma exploration](https://www.figma.com/design/rROD8ctH9UfPGAMrRrOzHe/Karbon-Design-system?node-id=25845-7488).

- Rich text: Body/SM, Heading/SM for section titles, Body/XS for supporting text; use actual Karbon styles. Block gap 12, heading-to-body gap 4.
- Structured list: flat grouped rows, Label/SM titles and Body/XS descriptions; link names when navigable. Inline references use link/default. Typed inline icon reference is comparison-only.
- Object results: compact neutral bordered card for independent results; flat list for many results. Card padding 8, radius 8, icon container 28, icon 16, title/description gap 0. Neutral foreground; whole card navigates, neutral hover and focus/default. [Card](https://www.figma.com/design/rROD8ctH9UfPGAMrRrOzHe/Karbon-Design-system?node-id=25862-8396). Application links must target the relevant application, not merely candidate identity. Entity icon selection remains open.
- Tables: choose by comparison intent, not breakpoint. Flat with row dividers, Label/XS header and Body/Compact/XS cells; internal horizontal overflow, RTL initial alignment, preserve identifier column when feasible. Sticky behavior and renderer support remain unvalidated.
- Metrics: flat label/value summary. Chart: bordered neutral container, padding/radius 12, title, time range/unit, plot, legend if needed; interpretation outside. Chart system, data palette and interactions are out of scope; plot is illustrative.
- Proposal: preserve distinct reviewable container; suggestions are not executed actions. No Magic foreground for ordinary content.
- Mixed response specimens at 320 and 400: [Figma](https://www.figma.com/design/rROD8ctH9UfPGAMrRrOzHe/Karbon-Design-system?node-id=25863-10021). No new Karbon master. Actual renderer, permissions, navigation, keyboard focus and overflow behavior require implementation validation. Final visual header recheck remains open.

## Maintenance

Record new design decisions here with their status, scope, date and evidence. Update the owning Karbon/Content documents only for approved reusable contracts. Product behavior changes must go to the canonical product source and approved requirements. Avoid duplicating those contracts here.

## Shell and navigation — current release checkpoint (2026-12-20)
Current release is Light only. F02 and custom identity gradients are deferred research, not production assets. Use native AI Spark for launcher, conversation workspace trigger and generating indicator; Bolt for automation workspace trigger; Chat Bubble and Bolt in workspace menu. Functional label «دستیار», descriptor «دستیار هوش مصنوعی», no subbrand. Existing Karbon tokens only.
- Header 52px, title single-line ellipsis, fixed 32px actions; direct Dock/Undock (not More), floating minimize and docked hide. Automation has no conversation picker/new-chat/composer. Rename/delete/archive conversation actions out of scope. Tooltips: «نمایش در کنار صفحه»، «نمایش شناور»، «کوچک کردن»، «پنهان کردن دستیار»، «گفت‌وگوی جدید»، «تغییر بخش»; full title on truncation is recommended.
- Display mode Floating/Docked is independent of Visible/Hidden. Proposed initial Hidden/Floating, retain explicit mode preference across sessions, not visibility. Nonmodal, no backdrop; hide restores launcher and reopen restores session. No background badge/spinner or automatic opening.
- Reference width 400px, narrow 320px, default floating height 600px; docked uses available height. Fixed header/footer, independent body scroll, internal table horizontal scroll. No user resize/fullscreen in scope. Adaptive draft cap 120px or less; 60px at 320px panel height is illustrative, not a breakpoint. If host cannot accommodate docked layout, proposed fallback Floating without overwriting preference; host minimum width and fallback controls need engineering agreement.
- Picker: 320px surface, 8px padding, 32px search/rows, neutral active row, single-line titles, fixed search and scrolling list. Sort by last message, not visit; groups today, preceding six days, older; omit empty groups. Search title across history, live results, preserve groups, reset query on close. Empty history hides search; no results retains search. Loading/error use standard patterns. Select closes, active selection only closes; outside click/Escape restores focus. No content search, highlight, rename/delete/archive/pin/multi-select.
- New conversation opens empty welcome, up to three prompts, empty composer, retains mode/current page context. Empty current view is a no-op; create history record on first submitted message (including direct starter prompt). Preserve previous draft and operation state; no confirmation if no data loss.
- Proposed session contract: preserve active workspace/conversation, automation detail/tab, per-conversation draft and scroll where feasible across hide, mode, route, workspace and conversation changes. First automation visit opens list. Clear transient popovers/search. Background generation and operations should continue; never treat navigation as Stop/Cancel. On refresh retrieve authoritative operation status, never infer or blindly retry. Draft persistence beyond session not required; sign-out/organization change isolates and clears local state. Backend support for background streaming, reload recovery, session boundaries and draft storage is open.
- Ambient context is read-only 28px, icon16/text12, tertiary on muted neutral, single line, absent consumes no space. Update with authorized host route, retain draft; snapshot authorized entity context at message submission, not response completion. Later navigation must not retarget prior requests or confirmed operations. Supported entity types and ambiguity resolution are open host/service contracts. No manual context, attachment, reply/quote or voice in current release.
- Response content: flat RTL rich text, Body/SM, Heading/SM, Body/XS supporting, block gap12, heading gap4 (exact styles visual QA). Inline authorized job/application links use link/default and underline; preserve conversation on host navigation. Independent object cards, tables scroll internally (368px table in 288px viewport at 320px panel), chart uses actual data, explicit subset title and accessible text summary. Copy meaningful textual representation; serialization and navigation contracts open.
- Figma evidence: long title 12189:8655; restricted height 12193:8681; picker results 12196:8799, no results 12196:8898, empty history 12196:8997; rich text 12180:8726; chart 12127:8600. Twelve obsolete More glyphs and four automation Spark overrides corrected. Picker state specimens detached only locally; no master publish. Visual QA and runtime QA pending.


## Execution & Confirmation — design checkpoint (2026-12-20)

Design complete (8/8 review tasks); runtime QA remains open. Awaiting confirmation and executing replace Composer in the footer; five terminal outcomes are inline and restore the draft/Composer. Single and bulk share one variant; confirmation identifies exact action, target/count and scope, with equal-width neutral primary action-specific confirm and secondary cancel. No synthetic user message required. Executing uses spinner, no cancellation unless supported by service; hiding/switching conversation does not cancel. Stop generation is distinct from operation execution. No duplicate confirm, stale keyboard bypass or blind mutation retry. Partial completion reports actual successful/failed counts and available reasons outside card; any new mutation requires revalidation and confirmation. Unknown is not failure; verify authoritative status first. No dedicated retry/check-status button in current scope.

Local _Operation Card (12157:8556): seven variants, Title and Supporting text properties, 12px padding/section gap, 4px text gap, 8px icon/action gap, 16px status icon aligned to first title line, 14px primary title and 12px secondary description. Semantic icon only: success, secondary (cancelled), error, warning, secondary (unknown). Neutral card surface; Karbon buttons; no DS publication. Fluid width, hug height, wrap text without truncation. Figma section 12093:25827; bulk title updated; narrow specimens 12205:8760 verified structurally and visually at 288px card width in 320px lane (140px confirmation, 114px unknown). Specimens are component-level, not full shell runtime tests. Production confirmation labels must be action-specific; specimen uses generic confirm. Pending engineering: authorized target snapshot, idempotency, reconnect/status lookup, access revalidation, background execution and keyboard blocking. Automations review and final ZIP remain pending.


## Automations — final handoff checkpoint (2026-12-20)

List: full-width create screening action; whole card navigates to detail; neutral chevron fg/secondary; name, type, status tag, all three verdict counts including zero when evaluated; no results distinct from no automations. Empty list retains create action. Create opens new conversation and directly submits a user request to create screening, not a wizard or activation; preserve display mode and previous thread. Detail: consistent name across Settings/Results/History; back to list; read-only settings, edit via assistant. Verdict labels: واجد شرایط / نیاز به بررسی / نامناسب. Resume Card local six variants: 16px semantic icon next to applicant link (check/error/warning), no colored side border or duplicate expanded tag; score/disclosure and action text retained; verdict distinct from action. Tooltip and accessible label identify verdict. History read-only, newest first, date groups, time and revision, distinguish preview from live. Active tag truncation fixed. Narrow card specimen 12212:22384 (288px in 320px lane) structurally reflows; results instances visually checked. Empty specimen 12208:8868. User waived further design polish; existing Stop glyph retained, intended temporary pause semantics and tooltips توقف اتوماسیون / فعال‌سازی مجدد / آرشیو اتوماسیون. Pause/archive effects on in-flight evaluations, authorization, confirmation, revision lifecycle, pagination and timezone remain product/service contracts. Light mode only; no F02, no DS publication. Design handoff ready with documented runtime dependencies; no claim of implementation QA.
