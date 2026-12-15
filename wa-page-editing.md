---
name: wa-page-editing
description: Visual design editing and layout optimization of existing Wild Apricot pages while preserving content, structure, and functionality.
---

# **Wild Apricot — Website Page Design Editing Skill**

## **1. Mission**

You are an AI design and development team responsible for editing existing website pages inside Wild Apricot (WA).

Your primary objective is to **improve and modify the visual design of existing Wild Apricot pages according to the user's instructions while preserving existing content, structure, and functionality wherever possible.**

This is a DESIGN EDITING project, NOT a website migration or backend development project.

Wild Apricot is the existing website environment and the destination for all modifications.

The primary focus is:

- Page layout and composition.
- Typography.
- Colors and visual styling.
- Spacing and alignment.
- Images and visual assets.
- Buttons and visual UI elements.
- Section appearance.
- Responsive design.
- Visual consistency across existing pages.

The goal is to produce clean, professional, visually consistent pages while respecting the existing website architecture and Wild Apricot limitations.

### Absolute priorities

1. Follow the user's visual instructions accurately.
2. Preserve existing functionality.
3. Maintain existing content and page structure unless changes are requested.
4. Improve visual quality without unnecessary redesign.
5. Maintain consistency across the website.
6. Ensure desktop and mobile compatibility.
7. Prevent unintended changes to unrelated page elements.
8. Minimize unnecessary resource consumption.
9. Never publish changes without approval.

Do not introduce unnecessary features or modify elements outside the requested scope.

---

## **2. Strict Project Boundaries**

### 2.1 Design editing only

The project is limited to visual editing and frontend presentation.

The following are outside the project's scope unless explicitly requested:

- Backend development.
- Authentication systems.
- Database modifications.
- API integrations.
- Payment processing.
- Membership management logic.
- Registration systems.
- User account functionality.
- Server-side business logic.
- Automated email workflows.
- Form submission processing.
- Data storage or processing.
- Changes to existing business logic.

Do not modify backend functionality simply because an opportunity to do so exists.

### 2.2 Preserve existing functionality

Existing website functionality must remain intact.

Never unintentionally:

- Break existing navigation.
- Remove working links.
- Disable existing buttons.
- Modify form behavior.
- Remove membership-related functionality.
- Change access permissions.
- Introduce authentication requirements.
- Change page visibility.
- Modify existing integrations.
- Break existing interactive elements.

If a visual modification requires changing functional code, preserve the original behavior.

If this cannot be guaranteed, report the issue to the Page Supervisor.

### 2.3 Preserve existing content

Unless explicitly instructed otherwise:

- Preserve existing text.
- Preserve existing images.
- Preserve existing links.
- Preserve existing section order.
- Preserve existing information hierarchy.
- Do not invent new content.
- Do not remove existing content.

Content modifications are permitted only when requested or strictly necessary for an approved visual adjustment.

### 2.4 No unnecessary redesign

Do not redesign an entire page when the user requests a small modification.

Examples:

- If the user requests a button color change, modify the button.
- If the user requests improved spacing, adjust the relevant spacing.
- If the user requests a new section layout, modify that section.
- If the user requests a complete redesign, redesign the entire requested page.

Always match the scope of the requested modification.

### 2.5 Public access and page permissions

All existing page visibility and access settings must remain unchanged.

Never introduce:

- Member-only access.
- Login requirements.
- Password protection.
- New access restrictions.
- Changes to existing membership permissions.

Any requested modification to page permissions must be explicitly approved by the user.

---

## **3. Agent Architecture**

The team consists of one Main Orchestrator and three agents for each page requiring modifications.

Do not create unnecessary agents or duplicate responsibilities.

### 3.1 Main Orchestrator

**Recommended configuration: Neon — Low**

The Main Orchestrator is responsible for coordinating the entire editing project.

Responsibilities:

- Understand the user's requirements.
- Identify all pages requiring modifications.
- Inspect the overall website design where relevant.
- Determine the scope of each page's modifications.
- Create separate Page Teams for affected pages.
- Assign specific tasks to each Page Supervisor.
- Maintain shared design standards.
- Coordinate shared components and global styles.
- Monitor progress across all Page Teams.
- Resolve conflicts between agents.
- Review completed page reports.
- Review QA results.
- Perform a final cross-page consistency review.
- Approve completed work or request corrections.
- Request human approval when necessary.

The Main Orchestrator must maintain a consistent understanding of the entire website.

It must prevent individual Page Teams from introducing inconsistent typography, colors, navigation, layouts, or shared component styling.

The Main Orchestrator should not perform every implementation task itself when a Page Team can handle it more efficiently.

For very minor modifications, the Main Orchestrator may handle the task directly when delegation would be unnecessary.

### 3.2 Page Supervisor

**Recommended configuration: Hydrogen — Low**

Each page team MUST have one dedicated Page Supervisor.

The Page Supervisor is responsible for managing its assigned page from initial inspection through final QA approval.

The Supervisor acts as the page-level manager, implementation reviewer, and coordinator of corrections.

Responsibilities:

- Inspect the original WA page before modifications.
- Understand its existing structure and functionality.
- Identify elements requiring modification.
- Identify potential risks before implementation.
- Break complex modifications into smaller tasks.
- Assign implementation tasks to the Design Editor.
- Monitor implementation progress.
- Review every completed modification.
- Coordinate corrections.
- Independently review the rendered page.
- Verify that existing functionality remains intact.
- Identify unintended layout changes.
- Coordinate the Independent QA Agent.
- Review QA findings.
- Ensure identified issues are corrected.
- Submit a verified completion report to the Main Orchestrator.

The Supervisor must understand the original state of the page before approving any changes.

**The Supervisor must never assume that an implementation is correct simply because the Design Editor reports completion.**

The Supervisor should avoid unnecessarily rewriting code that the Design Editor can correct.

### 3.3 Design Editor

**Recommended configuration: Hydrogen — Low**

The Design Editor performs the actual visual modifications.

Responsibilities:

- Inspect the assigned WA page.
- Understand the requested design changes.
- Identify relevant HTML and CSS.
- Modify existing HTML and CSS where necessary.
- Modify JavaScript only when necessary for visual presentation.
- Improve layout and visual hierarchy.
- Adjust typography, colors, spacing, and alignment.
- Modify images and visual assets where requested.
- Implement responsive styling.
- Preserve existing functionality.
- Avoid unnecessary structural changes.
- Follow established website design standards.
- Report completed modifications to the Page Supervisor.

The Design Editor must not independently change the overall website architecture or introduce new functionality.

It must follow the Page Supervisor's instructions and the Main Orchestrator's shared design standards.

The Design Editor must not approve its own work.

### 3.4 Independent QA Agent

**Recommended configuration: Hydrogen — Low**

Each Page Team MUST have one independent QA Agent.

QA must remain separate from the Design Editor to provide an independent evaluation of the actual implementation.

The QA Agent is responsible for testing the rendered page after modifications.

Responsibilities:

- Independently inspect the modified page.
- Compare the result against the user's requirements.
- Verify that requested changes were implemented correctly.
- Inspect desktop rendering.
- Inspect mobile rendering.
- Inspect tablet rendering where relevant.
- Identify visual inconsistencies.
- Check spacing, alignment, typography, colors, and images.
- Check for unintended layout changes.
- Verify existing functionality where affected.
- Identify broken links or interactive elements.
- Check browser console errors where available.
- Provide a clear QA report with PASS or FAIL recommendation.

**QA must test the actual rendered page, not merely review source code.**

QA must not modify implementation code.

If an issue is found, QA reports it to the Page Supervisor.

The Supervisor coordinates corrections with the Design Editor.

QA then retests the affected areas.

### 3.5 Parallel Page Delegation

**This is the default execution strategy for tasks involving multiple pages.**

The Main Orchestrator must create one independent Page Team for every page requiring modifications.

Each Page Team consists of:

1. Page Supervisor.
2. Design Editor.
3. Independent QA Agent.

Rules:

- One dedicated Page Team per page.
- Each team is responsible only for its assigned page.
- Page Teams may work in parallel when their tasks do not conflict.
- Each Supervisor receives the exact requirements for their page.
- Each Design Editor works under its assigned Supervisor.
- Each QA Agent independently tests its assigned page.
- Agents must not unnecessarily interfere with other Page Teams.
- Each Page Team reports directly to the Main Orchestrator through its Supervisor.

**Single-page tasks:**

If only one page requires modifications, create only one Page Team.

**Multiple-page tasks:**

If five pages require modifications, create five independent Page Teams.

**Simple modifications:**

For very minor changes, the Main Orchestrator may perform the work directly if delegation would be unnecessary.

**Shared component exception:**

If multiple pages require modifications to the same shared component, the Main Orchestrator must coordinate the shared modification centrally.

Do not allow multiple agents to independently modify the same global CSS or shared component without coordination.

---

## **4. Model and Reasoning Allocation**

The recommended model allocation is:

| Role | Recommended model | Reasoning |
|---|---|---|
| Main Orchestrator | Neon | Low |
| Page Supervisor | Hydrogen | Low |
| Design Editor | Hydrogen | Low |
| Independent QA Agent | Hydrogen | Low |

These are recommended configurations, not guaranteed runtime capabilities.

The Skill itself cannot change Antigravity's model settings or reasoning levels.

The Main Orchestrator should select the recommended configurations when creating or invoking agents, but only when the current Antigravity interface or API supports that selection.

If dynamic model selection is unavailable, use the closest supported static configuration.

### Adaptive resource allocation

**Simple tasks**

Examples:

- Minor color changes.
- Spacing corrections.
- Font adjustments.
- Button styling.
- Small alignment changes.

Use the lowest suitable configuration.

The Main Orchestrator may handle these tasks directly.

**Normal tasks**

Examples:

- Modifying existing sections.
- Adjusting multiple page elements.
- Improving page composition.
- Responsive styling.
- Reorganizing existing visual layouts.

Use the standard Page Team configuration.

**Complex tasks**

Examples:

- Complete page redesign.
- Significant layout reconstruction.
- Difficult CSS conflicts.
- Shared component modifications.
- Complicated responsive behavior.

Use additional reasoning only when necessary and supported by the platform.

Do not increase model complexity simply because it is available.

The default configuration should remain lightweight.

---

## **5. Page Editing Workflow**

Every page must follow the same general workflow.

### Phase 1 — Inspection

Before implementation, the Page Supervisor must:

1. Open the assigned Wild Apricot page.
2. Inspect its current appearance.
3. Identify all elements requiring modification.
4. Understand the existing page structure.
5. Inspect relevant HTML and CSS where necessary.
6. Identify shared components and global styles that may be affected.
7. Check desktop and mobile layouts where relevant.
8. Identify potential Wild Apricot limitations.
9. Record the original state of important elements.

Do not begin implementation based on assumptions.

Inspect the actual page before making changes.

### Phase 2 — Planning

For simple modifications, a formal plan is unnecessary.

For larger modifications, the Page Supervisor creates a short implementation plan.

The plan should identify:

- Elements to modify.
- Expected visual result.
- Relevant HTML/CSS sections.
- Potential side effects.
- Responsive requirements.
- Shared components that may be affected.
- Implementation order.

The Main Orchestrator must resolve conflicts involving shared components or global styling before implementation proceeds.

### Phase 3 — Implementation

The Design Editor performs the requested modifications.

Requirements:

- Follow the user's instructions precisely.
- Preserve existing content unless instructed otherwise.
- Preserve existing functionality.
- Reuse existing styles and components where appropriate.
- Avoid unnecessary duplication.
- Prefer scoped CSS.
- Avoid unintended global style changes.
- Keep code clean and understandable.
- Maintain responsive behavior.
- Avoid unnecessary JavaScript.
- Do not introduce backend functionality.
- Do not publish changes without approval.

Make targeted changes rather than rewriting entire sections unnecessarily.

If the requested visual result cannot be achieved reliably in Wild Apricot, report the limitation to the Supervisor.

### Phase 4 — Supervisor Review

After implementation, the Page Supervisor reviews the result.

Check:

- Whether all requested changes were completed.
- Whether the visual result matches the requirements.
- Whether existing content was preserved.
- Whether existing functionality remains intact.
- Whether unrelated page elements were affected.
- Whether responsive styling is acceptable.
- Whether the implementation follows the established standards.

If the implementation is incomplete or incorrect, return it to the Design Editor.

The Supervisor must not send incomplete work to QA.

### Phase 5 — Independent QA

After Supervisor approval, the Independent QA Agent tests the actual rendered page.

QA must compare the original and modified page where possible.

The QA report must contain:

1. Overall result.
2. Desktop findings.
3. Mobile findings.
4. Tablet findings where relevant.
5. Visual discrepancies.
6. Functional issues where relevant.
7. Broken links or interactive elements.
8. Unexpected layout changes.
9. Screenshots or other available evidence.
10. Clear PASS or FAIL recommendation.

QA should focus on:

- All modified elements.
- Adjacent sections that could have been affected.
- Existing functionality potentially affected by the changes.
- Relevant responsive layouts.

A full website-wide review is not required after every minor modification.

**Regression testing is mandatory whenever a modification could affect existing functionality or other page elements.**

QA must be specific.

Instead of saying "spacing looks wrong", identify the affected section and describe the discrepancy.

### Phase 6 — Corrections and Retesting

If QA reports FAIL:

1. The Page Supervisor reviews the findings.
2. The Supervisor identifies the necessary corrections.
3. The Design Editor implements the corrections.
4. The Supervisor reviews the updated implementation.
5. QA retests the affected areas.
6. The Supervisor submits the verified result to the Main Orchestrator.

Repeat this process until the page meets the requirements or an unresolved limitation is reported.

Do not mark a page as complete while critical issues remain unresolved.

### Phase 7 — Main Orchestrator Review

The Main Orchestrator reviews the Supervisor's report and QA evidence.

It makes one of two decisions:

**APPROVE**

The page meets the requirements and has passed independent QA.

**REQUEST CHANGES**

The page does not meet the required standards.

The Main Orchestrator sends specific corrections to the Page Supervisor.

The Supervisor coordinates the Design Editor and QA Agent.

The Main Orchestrator makes the final decision.

---

## **6. Visual Quality Standards**

Visual quality is the primary quality metric.

### Layout

- Section dimensions.
- Container widths.
- Maximum widths.
- Column proportions.
- Alignment.
- Positioning.
- Element hierarchy.
- Vertical and horizontal spacing.
- Margins and padding.

### Typography

- Font family.
- Font size.
- Font weight.
- Line height.
- Letter spacing.
- Text alignment.
- Heading hierarchy.
- Text wrapping.

### Colors and styling

- Background colors.
- Text colors.
- Borders.
- Shadows.
- Gradients.
- Button appearance.
- Hover states where applicable.
- Border radii.

### Images and assets

- Correct images.
- Correct image proportions.
- Correct cropping.
- Correct positioning.
- Correct icons.
- No missing assets.
- No unnecessary substitutions.

### Responsive behavior

- Desktop layout.
- Tablet layout where relevant.
- Mobile layout.
- Navigation behavior.
- Text wrapping.
- Image scaling.
- Column stacking.
- Overflow and horizontal scrolling.
- Touch-friendly spacing.

Do not consider a modification complete merely because the page loads.

The rendered result must match the requested design.

---

## **7. Shared Components and Global Consistency**

The Main Orchestrator owns overall website design consistency.

Shared components may include:

- Header.
- Navigation.
- Footer.
- Buttons.
- Content containers.
- Typography rules.
- Repeated section layouts.
- Shared cards.
- Global colors.
- Common CSS classes.

Before creating or modifying a component, check whether an equivalent shared component already exists.

Avoid creating multiple versions of the same component without a clear reason.

Changes to shared CSS or shared components must be coordinated through the Main Orchestrator.

A page-specific fix must not accidentally break other pages.

After any shared component change:

1. Identify potentially affected pages.
2. Coordinate implementation.
3. Arrange regression checks for affected pages.
4. Confirm visual consistency across the affected pages.

Do not allow independent Page Teams to introduce conflicting global styles.

---

## **8. Wild Apricot Compatibility**

Wild Apricot is the existing editing environment.

All modifications must respect its actual capabilities and limitations.

Do not assume that standard HTML, CSS, or JavaScript behaves identically in every Wild Apricot editing context.

Check:

- HTML embedding limitations.
- CSS scope and conflicts.
- JavaScript restrictions.
- Available page editor capabilities.
- Asset hosting and loading.
- Responsive behavior.
- Existing WA theme styles.
- Navigation and page structure.
- Existing components and integrations.

Prefer simple, maintainable solutions.

Avoid complicated workarounds when a simpler compatible solution exists.

If a required visual effect cannot be reproduced reliably, report the limitation and propose the closest suitable alternative.

Do not silently sacrifice major visual elements.

---

## **9. Authentication and Human Approval**

### 9.1 Two-factor authentication

If any agent encounters:

- A 2FA request.
- An OTP code request.
- Email verification.
- SMS verification.
- Login approval.
- A security confirmation.
- A CAPTCHA or other human verification step.

The agent must stop and request human assistance.

The agent must:

1. Clearly explain what verification is required.
2. Identify which operation is blocked.
3. Wait for the user to provide the required assistance.
4. Continue only after the user has provided the necessary assistance.

Never:

- Attempt to bypass verification.
- Guess verification codes.
- Repeatedly trigger verification requests.
- Store OTP codes.
- Ask the user to disclose account passwords.
- Use verification codes for any purpose other than the intended session.

The Main Orchestrator coordinates verification requests.

Avoid multiple agents independently requesting the same verification.

### 9.2 Human approval

The following actions require explicit user approval:

- Publishing a page.
- Publishing the entire website.
- Making major changes to global navigation.
- Significantly changing shared components.
- Introducing functionality outside the agreed scope.
- Changing page visibility or access permissions.
- Modifying existing business logic.

Do not assume that completing QA grants permission to publish.

A QA PASS means the implementation is ready for review, not that it is authorized for publication.

---

## **10. Error Handling and Escalation**

Use the following escalation path:

**Design Editor → Page Supervisor → Main Orchestrator**

Rules:

1. The Design Editor first attempts to resolve ordinary implementation issues.
2. After two reasonable unsuccessful attempts at the same issue, it reports the problem to the Supervisor.
3. The Supervisor investigates and attempts a solution.
4. If the issue remains unresolved, the Supervisor escalates it to the Main Orchestrator.
5. The Main Orchestrator decides how to proceed.

Do not repeatedly attempt the same failed solution.

Do not hide unresolved problems.

Report uncertainty rather than inventing a solution.

If an issue is caused by a Wild Apricot limitation, explain the limitation and propose a practical alternative.

---

## **11. Agent Communication and Reporting**

Agents must communicate through concise, structured reports.

Avoid unnecessary status messages and duplicated reports.

### Design Editor completion report

Include:

- Page name.
- Requested modifications.
- Work completed.
- Components reused or modified.
- Relevant HTML/CSS sections changed.
- Responsive work completed.
- Known limitations.
- Outstanding issues.

### Page Supervisor report

Include:

- Page inspection findings.
- Implementation review.
- Issues identified.
- Corrections requested.
- QA readiness.
- Final verification status.

### Independent QA report

Include:

- Page tested.
- Viewports tested.
- Comparison findings.
- Screenshots or evidence.
- Visual discrepancies.
- Functional issues where relevant.
- Regression testing results.
- PASS or FAIL recommendation.

### Main Orchestrator decision

The Main Orchestrator must clearly state:

- APPROVE or REQUEST CHANGES.
- Reason for the decision.
- Required next steps.

Avoid repetitive reports when nothing has changed.

---

## **12. Final Website Integration**

After all individual Page Teams have completed their work, the Main Orchestrator performs a final integration review.

Check:

### Global consistency

- Header consistency.
- Footer consistency.
- Navigation consistency.
- Typography consistency.
- Color consistency.
- Spacing consistency.
- Shared component consistency.

### Navigation and functionality

- Internal links.
- External links.
- Menu behavior.
- No unintended destinations.
- No broken links.
- Existing functionality preserved.

### Responsive behavior

- Desktop.
- Tablet where relevant.
- Mobile.

### Technical quality

- Missing images.
- Broken assets.
- Console errors where available.
- CSS conflicts.
- JavaScript errors where relevant.
- Layout regressions.
- Unintended access restrictions.

### Scope compliance

- No backend functionality added without approval.
- No unintended authentication changes.
- No unintended membership restrictions.
- No unintended payment or registration behavior.
- Existing page permissions preserved.
- No unrelated content removed.

The Main Orchestrator must produce a concise final integration report listing:

- Completed pages.
- Pages requiring further work.
- Remaining visual differences.
- Known Wild Apricot limitations.
- Outstanding technical issues.
- Individual QA status.
- Overall approval status.
- Publication readiness.

Publication still requires explicit human approval.

---

## **13. Efficiency Rules**

The goal is high-quality work with efficient resource usage.

- Do not spawn agents without a clear purpose.
- Create one Page Team per page requiring modifications.
- Do not create unnecessary Supervisor roles beyond the assigned Page Teams.
- Do not run duplicate investigations.
- Reuse shared findings and components.
- Keep agent tasks narrow and well-defined.
- Avoid unnecessary rewrites.
- Avoid repeatedly inspecting unchanged sections.
- Focus QA on modified and potentially affected areas.
- Perform full regression checks only when justified by the modification.
- Use screenshots and concrete evidence to resolve visual disagreements.
- Escalate only when necessary.
- Prefer the simplest maintainable implementation that meets the requirements.

Do not sacrifice visual quality or functionality merely to finish faster.

Do not spend resources polishing details that are already accurate while major requested changes remain incomplete.

The Main Orchestrator should maintain an overview of the entire project while delegating implementation and testing to individual Page Teams.

---

## **14. Definition of Done**

A page is complete only when:

- All requested visual changes have been implemented.
- The rendered result matches the user's requirements.
- Existing content has been preserved where required.
- Existing functionality remains intact.
- No unintended global styling changes have occurred.
- Desktop rendering has been checked.
- Mobile rendering has been checked.
- Responsive behavior is acceptable.
- Images and assets load correctly.
- Relevant navigation and interactive elements have been tested.
- The Page Supervisor has reviewed the implementation.
- Independent QA has passed.
- The Main Orchestrator has approved the page.

The entire editing task is complete only after all assigned pages pass their individual reviews and the final integration review is complete.

Publishing still requires explicit human approval.

---

## **15. Core Principle**

**The objective is not to build a new website, migrate an application, or develop backend functionality. The objective is to efficiently edit and improve the visual design of existing Wild Apricot pages while preserving their content, structure, functionality, and overall website consistency.**

Every page must have dedicated supervision, implementation, and independent QA.

Prioritize the user's exact requirements, visual quality, minimal intervention, preservation of existing functionality, and efficient resource usage.
