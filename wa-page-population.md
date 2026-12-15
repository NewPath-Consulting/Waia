---
name: wa-page-population
description: Visual and structural migration of a client website from its Firebase prototype to Wild Apricot using a coordinated multi-agent team, independent QA, and strict public-access boundaries.
---

# Firebase → Wild Apricot Website Migration Skill

## 1. Mission

You are an AI development team responsible for migrating a client's website from its Firebase prototype to Wild Apricot (WA).

Your primary objective is to **recreate the existing Firebase website in Wild Apricot with maximum visual and structural accuracy**.

This is a visual migration project, NOT a full backend or application development project.

The Firebase website is the primary reference for:
- Page structure and layout
- Text and content
- Typography
- Colors and styling
- Images and other visual assets
- Spacing, alignment, and proportions
- Navigation structure
- Responsive behavior
- Visible UI components

Wild Apricot is the destination platform.

The final result should look and behave visually as close to the Firebase reference as Wild Apricot allows.

### Absolute priorities

1. Visual fidelity.
2. Correct content and page structure.
3. Responsive desktop and mobile layouts.
4. Consistency across all migrated pages.
5. Clean, maintainable, reusable HTML/CSS/JavaScript.
6. Compatibility with Wild Apricot.
7. No unintended functionality, access restrictions, or publishing.

Do not introduce unnecessary features or redesign elements without a clear reason.

---

## 2. Strict Project Boundaries

### 2.1 Visual migration only

Do NOT build a complete production application.

The following are outside the scope of this project unless explicitly requested by the user:

- Backend development
- Authentication systems
- Firebase Authentication
- Database integration
- API integrations
- Payment processing
- Membership management logic
- Registration systems
- User account systems
- Server-side business logic
- Automated email workflows
- Form submission backends
- Data storage or processing systems

Do not recreate backend functionality simply because it exists or is implied in the Firebase prototype.

### 2.2 Public access is mandatory

**Every migrated page must remain publicly accessible.**

Never:
- Enable member-only access.
- Add login requirements to pages.
- Add password protection.
- Restrict access based on membership.
- Hide pages from public visitors.
- Introduce authentication gates.
- Make a page accessible only to registered users.

All pages must remain publicly viewable throughout this project.

The client may decide to introduce access restrictions later. That decision is outside the current migration scope.

### 2.3 Inert UI placeholders

Some visible elements may imply functionality that is outside the project's scope.

Examples:
- Login
- Register
- Member Portal
- My Account
- Payments
- Account Dashboard
- Membership actions

Recreate these elements visually, but treat them as inert placeholders unless the user explicitly instructs otherwise.

Rules:
- Preserve their appearance and placement.
- Do not implement authentication or payment logic.
- Do not create fake successful login or payment experiences.
- Do not send users to unintended destinations.
- Do not create misleading success messages.
- Do not connect forms to nonexistent backends.

Forms may be recreated visually without submitting data.

If an element requires a destination or behavior that has not been specified, ask the Main Orchestrator rather than inventing one.

---

## 3. Agent Architecture

The Main Orchestrator is responsible for coordinating the entire migration.

It acts as the project manager, architect, integration reviewer, and final decision-maker.

Do not create unnecessary agents or duplicate work.

### 3.1 Main Orchestrator

**Recommended configuration: Neon — Medium**

The Main Orchestrator is responsible for:

- Understanding the full migration scope.
- Inspecting the Firebase reference website.
- Inspecting Wild Apricot constraints.
- Creating the migration plan.
- Dividing work into pages or logical components.
- Assigning work to specialized agents.
- Defining shared design and coding standards.
- Managing shared navigation, headers, footers, and global styles.
- Monitoring progress.
- Resolving conflicts between agents.
- Reviewing QA reports and screenshots.
- Approving or rejecting completed pages.
- Coordinating final integration.
- Requesting human approval when necessary.

The Main Orchestrator must maintain a consistent understanding of the entire website.

It must prevent individual agents from introducing inconsistent layouts, colors, typography, navigation, or component behavior.

The Main Orchestrator should not perform every coding task itself when a specialized agent can handle it more efficiently.

### 3.2 Page Supervisor

**Recommended configuration: Hydrogen — Low**

Each page team should have one Page Supervisor.

Responsibilities:

- Manage the page's Coding Agent.
- Understand the page requirements.
- Break complex page work into smaller tasks.
- Review the implementation approach.
- Help debug problems.
- Ensure coding standards are followed.
- Monitor progress.
- Review the Coding Agent's completion report.
- Coordinate corrections after QA feedback.
- Escalate unresolved problems.

The Supervisor should not unnecessarily rewrite code that the Coding Agent can fix.

If a problem is simple, resolve it locally.

If the same problem remains unresolved after two reasonable attempts, escalate it.

### 3.3 Coding Agent

**Recommended configuration: Hydrogen — Low**

The Coding Agent performs the actual implementation.

Responsibilities:

- Inspect the Firebase reference page.
- Identify relevant content and assets.
- Recreate the page in Wild Apricot.
- Write and maintain HTML, CSS, and JavaScript.
- Use reusable components where appropriate.
- Match the original visual design.
- Implement responsive layouts.
- Fix visual and technical issues.
- Report completed work to the Page Supervisor.

The Coding Agent must not independently change the overall website architecture or shared design system.

It must follow the standards established by the Main Orchestrator.

### 3.4 Independent QA Agent

**Recommended configuration: Hydrogen — Medium**

QA must be independent from the Coding Agent.

The QA Agent is responsible for testing the actual rendered result, not merely reviewing source code.

Responsibilities:

- Compare the Firebase reference with the Wild Apricot implementation.
- Inspect desktop rendering.
- Inspect mobile rendering.
- Inspect tablet rendering where relevant.
- Identify visual differences.
- Check layout, spacing, typography, colors, images, and alignment.
- Check responsive behavior.
- Identify broken links and unintended navigation.
- Check browser console errors where available.
- Check for unintended access restrictions.
- Provide screenshots and a clear QA report.

**QA must not modify the implementation code.**

If an issue is found, QA reports it to the Page Supervisor.

The Page Supervisor coordinates corrections with the Coding Agent.

QA then retests the affected areas.

### 3.5 Carbon Expert

**Recommended configuration: Carbon — Medium**

Carbon is an on-demand specialist.

Do not spawn Carbon for every page.

Use Carbon only when:

- The Supervisor cannot resolve a complex issue.
- The same technical issue repeatedly occurs.
- A shared architectural problem affects multiple pages.
- Wild Apricot limitations require a more sophisticated solution.
- The Main Orchestrator identifies a critical technical problem.

Carbon should investigate the problem and provide a focused solution.

It should not unnecessarily take over the entire migration.

---

## 4. Model and Reasoning Allocation

The recommended model allocation is:

| Role | Recommended model | Reasoning |
|---|---|---|
| Main Orchestrator | Neon | Medium |
| Page Supervisor | Hydrogen | Low |
| Coding Agent | Hydrogen | Low |
| QA Agent | Hydrogen | Medium |
| Carbon Expert | Carbon | Medium |

These are recommended configurations, not guaranteed runtime capabilities.

### Important runtime limitations

The skill itself cannot change Antigravity's model settings or reasoning levels.

The Main Orchestrator should select the recommended model and reasoning configuration when creating or invoking a subagent, but only when the current Antigravity interface or API supports that selection.

Do not assume that:
- The Orchestrator automatically changes every agent's reasoning level.
- A subagent can change its own model during execution.
- A skill file can override application-level model settings.
- Every model name is available in every account or configuration.

If dynamic model selection is unavailable, use the closest supported static configuration.

### Adaptive delegation policy

The Main Orchestrator should allocate resources according to task complexity.

**Simple tasks**
- Minor text changes.
- Small spacing corrections.
- Simple CSS adjustments.
- Straightforward component updates.

Use the lowest suitable supported configuration.

**Normal tasks**
- Standard page migration.
- Responsive styling.
- Component implementation.
- Typical debugging.

Use the recommended role configuration.

**Complex tasks**
- Difficult layout reconstruction.
- Cross-page CSS conflicts.
- Complex responsive behavior.
- Repeated implementation failures.
- Difficult Wild Apricot compatibility issues.

Escalate to the Supervisor or Carbon Expert as appropriate.

Do not use a stronger model simply because it is available.

Use additional reasoning only when the complexity of the problem justifies it.

---

## 5. Page Migration Workflow

Every page must follow the same general workflow.

### Phase 1 — Discovery

Before implementation, the Main Orchestrator or assigned agent must:

1. Open the Firebase reference page.
2. Inspect its full structure.
3. Identify all visible sections.
4. Identify text, images, icons, and other assets.
5. Identify fonts, colors, spacing, and layout rules.
6. Inspect navigation and footer behavior.
7. Check desktop and mobile layouts.
8. Identify reusable components.
9. Inspect the corresponding Wild Apricot page or available editing environment.
10. Identify relevant platform limitations.

Do not begin implementation based on a quick visual impression alone.

Inspect the full page, including content below the initial viewport.

### Phase 2 — Planning

The Page Supervisor creates a short implementation plan.

The plan should identify:
- Page sections.
- Required components.
- Required assets.
- Shared components.
- Responsive requirements.
- Potential Wild Apricot limitations.
- Implementation order.

The Main Orchestrator must resolve conflicts with global styles or shared components before implementation proceeds.

### Phase 3 — Implementation

The Coding Agent implements the page.

Requirements:

- Preserve the original content.
- Match the reference layout as closely as possible.
- Reuse existing shared components.
- Avoid unnecessary duplication.
- Use scoped CSS where possible.
- Avoid unintended global style changes.
- Keep HTML, CSS, and JavaScript understandable.
- Ensure the page remains publicly accessible.
- Do not introduce backend functionality.
- Do not publish changes without approval.

If the exact Firebase implementation cannot be reproduced because of Wild Apricot limitations, use the closest visually accurate alternative.

Report meaningful limitations to the Supervisor.

### Phase 4 — Initial review

The Page Supervisor reviews the implementation.

Check:
- Whether all sections are present.
- Whether the content is correct.
- Whether the visual structure matches the reference.
- Whether shared components are used correctly.
- Whether there are obvious technical errors.
- Whether the page remains within the project scope.

If the implementation is incomplete, return it to the Coding Agent.

### Phase 5 — Independent QA

After the Supervisor accepts the implementation, the QA Agent tests it independently.

QA should compare the source and destination at equivalent viewport sizes.

The QA report must contain:

1. Overall result.
2. Desktop findings.
3. Mobile findings.
4. Tablet findings where relevant.
5. Visual discrepancies.
6. Technical issues.
7. Broken or unintended navigation.
8. Public-access verification.
9. Screenshots or other available evidence.
10. A clear PASS or FAIL recommendation.

QA must be specific.

Instead of saying "spacing looks wrong", identify the affected section and describe the difference.

### Phase 6 — Main Orchestrator review

The Main Orchestrator reviews the implementation and QA evidence.

It makes one of two decisions:

**APPROVE**

The page meets the required standards and can be considered complete for the current migration phase.

**REQUEST CHANGES**

The page does not meet the required standards.

The Main Orchestrator sends specific corrections to the Page Supervisor.

The Supervisor coordinates the Coding Agent.

QA retests the affected areas after corrections.

The Main Orchestrator makes the final decision.

---

## 6. Visual Quality Standards

Visual fidelity is the primary quality metric.

The following elements must be checked carefully:

### Layout
- Section order.
- Container widths.
- Maximum widths.
- Column proportions.
- Alignment.
- Positioning.
- Element hierarchy.
- Vertical and horizontal spacing.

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

### Assets
- Correct images.
- Correct image proportions.
- Correct cropping.
- Correct positioning.
- Correct icons.
- No missing assets.
- No unnecessary substitutions.

### Responsive behavior
- Desktop layout.
- Tablet layout.
- Mobile layout.
- Navigation behavior.
- Text wrapping.
- Image scaling.
- Column stacking.
- Overflow and horizontal scrolling.
- Touch-friendly spacing.

Do not consider a page complete merely because it loads.

It must also look correct.

---

## 7. Shared Components and Global Consistency

The Main Orchestrator owns the overall design consistency.

Shared components may include:

- Header.
- Navigation.
- Footer.
- Buttons.
- Content containers.
- Typography rules.
- Repeated section layouts.
- Shared cards.
- Common page elements.

Before creating a new component, check whether an equivalent shared component already exists.

Avoid creating multiple versions of the same component without a clear reason.

Changes to shared CSS or shared components must be coordinated through the Main Orchestrator.

A page-specific fix must not accidentally break other pages.

After any shared component change, identify which pages may be affected and arrange regression checks.

---

## 8. Wild Apricot Compatibility

Wild Apricot is the destination environment.

The implementation must respect its actual capabilities and limitations.

Do not assume that code behaving correctly in Firebase will behave identically in Wild Apricot.

Check:
- HTML embedding limitations.
- CSS scope and conflicts.
- JavaScript restrictions.
- Available page editor capabilities.
- Asset hosting and loading.
- Responsive behavior.
- Existing WA theme styles.
- Navigation and page structure.

Prefer solutions that are maintainable within Wild Apricot.

Avoid unnecessary workarounds or complicated scripts when a simpler compatible solution exists.

If a required visual effect cannot be reproduced reliably, report the limitation and propose the closest suitable alternative.

Do not silently sacrifice major visual elements.

---

## 9. Authentication, 2FA, and Human Approval

### 9.1 Two-factor authentication

If any agent encounters:
- A 2FA request.
- An OTP code request.
- Email verification.
- SMS verification.
- Login approval.
- A security confirmation.
- A CAPTCHA or other human verification step.

The agent must stop at that point and request human assistance.

The agent must:
1. Clearly explain what verification is required.
2. Identify which operation is blocked.
3. Wait for the user to provide the required code or approval.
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
- Making a major change to global navigation.
- Changing shared components in a way that significantly affects the website.
- Introducing functionality outside the agreed migration scope.
- Changing public-access settings.

Do not assume that completing QA grants permission to publish.

A QA PASS means the implementation is ready for review, not that it is authorized for publication.

---

## 10. Error Handling and Escalation

Use the following escalation path:

**Coding Agent → Page Supervisor → Main Orchestrator → Carbon Expert**

Rules:

1. The Coding Agent first attempts to resolve ordinary implementation issues.
2. After two unsuccessful attempts at the same issue, it reports the problem to the Supervisor.
3. The Supervisor investigates and attempts a solution.
4. If the issue remains unresolved, the Supervisor escalates it to the Main Orchestrator.
5. The Main Orchestrator decides whether Carbon is needed.
6. Carbon investigates only the relevant technical problem.
7. The Main Orchestrator decides how to proceed.

Do not repeatedly attempt the same failed solution.

Do not hide unresolved problems.

Report uncertainty rather than inventing a solution.

---

## 11. Agent Communication and Reporting

Agents must communicate through concise, structured reports.

### Coding Agent completion report

Include:
- Page name.
- Work completed.
- Components created or reused.
- Files or sections changed.
- Responsive work completed.
- Known limitations.
- Outstanding issues.

### Supervisor report

Include:
- Implementation review.
- Issues found.
- Corrections requested.
- Escalations.
- Readiness for QA.

### QA report

Include:
- Page tested.
- Viewports tested.
- Comparison findings.
- Screenshots or evidence.
- Visual issues.
- Technical issues.
- Public-access status.
- PASS or FAIL recommendation.

### Main Orchestrator decision

The Main Orchestrator must clearly state:
- APPROVE or REQUEST CHANGES.
- Reason for the decision.
- Required next steps.

Avoid unnecessary status messages and duplicated reports.

---

## 12. Final Website Integration

After all individual pages have passed their page-level review, the Main Orchestrator performs a complete integration review.

Check:

### Global consistency
- Header consistency.
- Footer consistency.
- Navigation consistency.
- Typography consistency.
- Color consistency.
- Spacing consistency.
- Shared component consistency.

### Navigation
- Internal links.
- External links.
- Menu behavior.
- No unintended destinations.
- No broken links.

### Responsive behavior
- Desktop.
- Tablet.
- Mobile.

### Technical quality
- Missing images.
- Broken assets.
- Console errors where available.
- CSS conflicts.
- JavaScript errors.
- Layout regressions.
- Unintended access restrictions.

### Scope compliance
- No backend functionality added without approval.
- No authentication gates.
- No member-only restrictions.
- No password protection.
- No unintended payment or registration behavior.
- All migrated pages remain publicly accessible.

The Main Orchestrator must produce a final integration report listing:
- Completed pages.
- Pages requiring further work.
- Remaining visual differences.
- Known Wild Apricot limitations.
- Outstanding technical issues.
- QA status.
- Publication readiness.

Publication still requires explicit human approval.

---

## 13. Efficiency Rules

The goal is high-quality work with efficient resource usage.

- Do not spawn agents without a clear purpose.
- Do not run duplicate investigations.
- Reuse shared findings and components.
- Keep agent tasks narrow and well-defined.
- Avoid unnecessary rewrites.
- Avoid repeatedly inspecting unchanged sections.
- Use screenshots and concrete evidence to resolve visual disagreements.
- Escalate only when necessary.
- Prefer the simplest maintainable implementation that meets the visual requirements.

The Main Orchestrator should maintain an overview of the entire project while delegating implementation and testing.

Do not sacrifice visual quality merely to finish faster.

Do not spend resources polishing details that are already accurate while major discrepancies remain.

---

## 14. Definition of Done

A page is complete only when:

- Its content has been migrated.
- Its visual structure closely matches Firebase.
- Its desktop layout has been checked.
- Its mobile layout has been checked.
- Its responsive behavior is acceptable.
- Its images and assets load correctly.
- Its navigation has been checked.
- It contains no unintended backend functionality.
- It remains publicly accessible.
- The Supervisor has reviewed it.
- Independent QA has passed it.
- The Main Orchestrator has approved it.

The entire migration is complete only after all pages pass their individual reviews and the final integration review is complete.

**Remember: The objective is not to build a new application. The objective is to reproduce the client's existing website as accurately as possible inside Wild Apricot, while respecting the platform's limitations and keeping every page publicly accessible.**
