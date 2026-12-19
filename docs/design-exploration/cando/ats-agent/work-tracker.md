# Work tracker — checkpoint 2026-12-19
## Resume here
Production design started in Section 25992:15796 on the real HR manager dashboard using identical first-use conversation content, three modes (Floating, Docked/Inline, Overlay). Overlay added with native Drawer variant; dashboard layering fixed for Floating and Overlay and composition screenshot checked. Docked title corrected. Remaining: docked dashboard internal responsive layout, overlay-specific controls and minimize/restore behavior. Latest menu icons corrected to chat bubble/bolt; F02 remains trigger. Selected state uses Hover proxy, visual QA pending. Popover 320px accepted; do not alter master width. Continue directly on production frames; keep exploration as reference.
## Done / working
Identity F02, shell, header A applied to 12 variants, native menu/picker specimens, response content, confirmation, feedback, context D2, onboarding, automation list C, detail/results/history exploration, responsive and edge specimens, integrated prototype. Done means design work exists, not release-ready.
## Next
- Finish production Shell QA; then Conversation, Execution, Automations and Creation. Navigation/picker work deferred until the user resumes it.
- Visual QA latest menu/picker (deferred) (alignment, selected treatment, RTL, long titles, 320 panel); contextual rename/delete and search/empty states. Verify native semantic selected state instead of Hover proxy.
- Migrate integrated specimens/prototype to current header/navigation; retire old history variants only after migration. Update tabs to «تنظیمات»; verify actual prototype interactions.
- Complete automation settings with duties/advantages/metadata and exact action mapping; decide default tab, lifecycle actions/confirmations, history layout, sorting/search/archive. Results use expandable rows and actual evidence.
- Validate creation conversation, preview/activation, context and draft preservation, responsive/keyboard/scroll, permissions and edge states.
- Final audit and handoff; do not publish Karbon without explicit request.
## Deferred / blockers
Composer height explicitly deferred. Conversation Message master automatic reflow release blocker in owning DS work. F02 dark/inverse/motion open. Header raw neutral fill token binding and instance override QA pending. Popover maxWidth cannot override in instance; accepted current width. Backend product authority unavailable earlier; audit not backend proof. Prototype Present mode not verified. Content brief missing earlier; new copy provisional. No fresh complete Figma audit in consolidation.
## Maintenance
Update after each decision/change, include status, evidence and next action. Documentation-only PR merge authorized by owner; no repeated confirmation. Do not imply unverified implementation or visual QA.
