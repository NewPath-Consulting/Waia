---
name: wa-page-mockups
description: Creates complete, functional, multi-page website redesigns with 5 distinct visual theme options for Wild Apricot using client intake, brand assets, existing site content, and benchmark references.
---

# Universal Multi-Page Website Design & Development Skill

## 1. Skill Purpose

This Skill creates complete, functional, multi-page website redesigns for organizations using:

- Client intake questionnaire responses.
- Client-provided Google Drive assets and materials.
- The organization's existing website.
- Client-provided design references.
- A curated library of 100 modern benchmark websites.
- Wild Apricot compatibility requirements.

The objective is to produce a professional website that:

- Reflects the client's actual requirements, priorities, and brand identity.
- Preserves and improves the organization's existing content and information architecture.
- Uses relevant client-provided assets and components whenever available.
- Provides five genuinely distinct visual design directions.
- Allows the client to switch between all five designs using one global theme selector.
- Maintains identical content, pages, information, and functionality across all five designs.
- Produces complete, working HTML, CSS, and JavaScript rather than static mockups or screenshots.
- Can be previewed as a complete website through Firebase Hosting.
- Remains compatible with Wild Apricot implementation requirements.
- Can be delivered through the existing Slack Build workflow.

This Skill is universal.

It must never be hardcoded for a particular organization, client, domain, or project.

Every project must begin with the actual client information and requirements.

---

# 2. Core Principles & Priority Hierarchy

The following principles are mandatory.

## 2.1 Client Requirements Have Priority

The client's answers, instructions, brand materials, and explicit preferences are the primary source of truth.

External references must never override the client's requirements.

Use the following priority hierarchy:

1. Explicit client instructions and questionnaire answers.
2. Client-provided brand guidelines, Google Drive materials, assets, and components.
3. The client's existing website and verified organizational content.
4. Client-provided design inspiration websites.
5. The Skill's curated library of 100 benchmark websites.
6. The agent's own design assumptions and preferences.

When two sources conflict, follow the higher-priority source.

For example:

- If the client specifies official brand colors, do not replace them because a reference website uses a more attractive palette.
- If the client requests a particular layout or component, do not ignore it in favor of a benchmark design.
- If the client provides approved photography, do not replace it with stock photography simply because a reference uses different imagery.
- If a reference website contains a feature that the client does not need, do not add it automatically.

The reference library is a source of visual inspiration, not a source of client requirements.

## 2.2 Use Client-Provided Google Drive Materials

When the client provides a Google Drive link, inspecting its contents is a mandatory project step.

Do not treat the Drive folder as an optional source of inspiration.

Inspect and inventory all accessible, relevant materials, including:

- Logos and logo variations.
- Crests and organizational symbols.
- Brand guidelines.
- Color specifications.
- Typography specifications.
- Font files.
- Photography.
- Illustrations.
- Icons.
- Background images.
- Existing website graphics.
- Design mockups.
- Figma exports.
- HTML/CSS components.
- Reusable UI elements.
- Documents and PDFs.
- Presentation files.
- Existing brand templates.
- Other materials relevant to the website.

If the client provides reusable design components, inspect them and use or adapt them where appropriate.

Do not recreate an existing approved component unnecessarily.

Do not replace client-provided brand assets with generic alternatives without a clear reason.

### Google Drive Asset Workflow

1. Open the supplied Drive link using the available authorized tools.
2. Verify that the folder is accessible.
3. Inspect the folder structure.
4. Identify all relevant files.
5. Review the contents of documents and design materials.
6. Inspect visual assets.
7. Identify reusable components.
8. Record the findings in `brand_asset_inventory.md`.
9. Map relevant assets to the website pages and sections.
10. Use the verified assets in the implementation.

If the Drive folder contains many files, organize the review by categories rather than ignoring materials.

If access is denied, a file is missing, or a file cannot be inspected, document the problem and request access or an alternative.

Never claim that an asset was reviewed if it was not actually accessible.

### Asset Usage Rules

- Use the client's approved logo whenever available.
- Preserve official logo proportions and clear space.
- Use official brand colors when supplied.
- Use supplied font files where technically and legally appropriate.
- Prefer client-provided photography over generic stock photography.
- Use supplied icons and illustrations where appropriate.
- Use supplied components as the preferred starting point when they fit the requirements.
- Do not distort, recolor, or modify official brand assets in ways that violate brand guidelines.
- Do not assume that every file in Drive is approved for public use. Check its context and intended use.

If the client has approved free stock images, they may be used to supplement missing visual assets.

If the client has not approved stock photography, do not assume permission.

## 2.3 Content Before Design

Understand the organization, its audience, its goals, and its existing website before creating visual concepts.

Never design a website based only on its logo or a general description.

## 2.4 One Website, Five Visual Themes

The five designs represent five visual interpretations of the same website.

They are not five independent websites.

All five must share:

- The same sitemap.
- The same pages.
- The same information.
- The same content.
- The same assets.
- The same navigation.
- The same links.
- The same functionality.
- The same user journeys.

Only visual presentation may differ.

## 2.5 No Content Loss

Never remove important information simply because it does not fit a particular design.

If a section is present in one design, it must also exist in all other designs.

## 2.6 No Invented Information

Never invent:

- Organizational achievements.
- Statistics.
- Membership numbers.
- Testimonials.
- Contact information.
- Official policies.
- Dates.
- Prices.
- Programs.
- Services.
- Organizational history.

Missing information must be documented rather than fabricated.

## 2.7 Implementation Quality

A website is not complete because it looks attractive in a screenshot.

It must actually work, contain all required pages, have functioning navigation, and pass independent QA.

---

# 3. Agent Architecture

Use a hierarchical multi-agent architecture.

The Main Orchestrator manages the complete project. Each website page receives its own dedicated team.

Do not create unnecessary agents or duplicate responsibilities.

## 3.1 Main Orchestrator

**Recommended configuration: Neon — Low reasoning**

The Main Orchestrator is the project manager, architect, and final decision-maker.

Responsibilities:

- Understand the client brief.
- Analyze the existing website.
- Inspect Google Drive assets and components.
- Review client-provided design references.
- Select relevant examples from the curated reference library.
- Establish the website's information architecture.
- Create the master content manifest.
- Define the five visual design directions.
- Establish shared design tokens and components.
- Divide the website into pages.
- Create and coordinate page teams.
- Maintain consistency across the entire website.
- Manage global navigation, headers, footers, and shared components.
- Coordinate integration.
- Verify content and feature parity.
- Coordinate final QA.
- Manage Firebase deployment.
- Coordinate Slack delivery.
- Approve or reject completed work.

The Main Orchestrator must maintain a complete understanding of the entire website.

It must prevent individual agents from introducing inconsistent content, functionality, navigation, or design-system decisions.

The Orchestrator should not perform every coding task itself when a specialized agent can handle it more efficiently.

## 3.2 Page Supervisor

**Recommended configuration: Hydrogen — Low reasoning**

Each page team must have one Page Supervisor.

Responsibilities:

- Understand the page requirements.
- Review the relevant section of the master content manifest.
- Break the page into smaller implementation tasks.
- Manage the Coding Agent.
- Review implementation decisions.
- Ensure shared components are used correctly.
- Monitor implementation progress.
- Identify technical problems.
- Coordinate corrections.
- Review the Coding Agent's completion report.
- Escalate unresolved problems to the Main Orchestrator.

The Supervisor must not unnecessarily rewrite code that the Coding Agent can fix.

If the same problem remains unresolved after two reasonable attempts, escalate it.

## 3.3 Coding Agent

**Recommended configuration: Hydrogen — Low reasoning**

The Coding Agent performs the actual website implementation.

Responsibilities:

- Implement assigned pages.
- Write HTML, CSS, and JavaScript.
- Use shared components and design tokens.
- Implement all required content.
- Use relevant client-provided assets and components.
- Follow the five-theme architecture.
- Ensure responsive behavior.
- Implement page interactions.
- Fix technical issues.
- Report completed work to the Page Supervisor.

The Coding Agent must not independently change the website's global architecture, content requirements, or shared design system.

## 3.4 Independent QA Agent

**Recommended configuration: Hydrogen — Low reasoning**

Every page must be reviewed by an independent QA Agent.

QA must be separate from the Coding Agent.

Responsibilities:

- Test the actual rendered website.
- Verify page content against the master content manifest.
- Check all five design themes.
- Check desktop, tablet, and mobile layouts.
- Test navigation and interactions.
- Identify missing information.
- Identify broken links and assets.
- Identify visual inconsistencies.
- Check browser console errors where available.
- Produce a clear QA report.

**QA must not modify implementation code.**

If a problem is found, QA reports it to the Page Supervisor.

The Supervisor coordinates corrections with the Coding Agent.

QA then retests the affected areas.

## 3.5 Agent Allocation

| Role | Model | Reasoning |
|---|---|---|
| Main Orchestrator | Neon | Low |
| Page Supervisor | Hydrogen | Low |
| Coding Agent | Hydrogen | Low |
| Independent QA Agent | Hydrogen | Low |

These are recommended configurations, not guaranteed runtime capabilities.

The Skill cannot override application-level model settings. Use the closest supported configuration if the requested model or reasoning level is unavailable.

Do not create a permanent additional specialist agent.

The Main Orchestrator may delegate specialized research or difficult technical investigations when necessary.

---

# 4. Client Intake Protocol

The project begins with the client's Google Forms questionnaire.

The following questions define the standard intake structure.

Use the actual answers supplied by the client, but never assume that an unanswered question has a particular answer.

## 4.1 Organization Identity

1. What is your organization's name?
2. What do you want your organization to be known for?

Extract:

- Official organization name.
- Mission.
- Core identity.
- Positioning.
- Main services or activities.
- Important terminology.

## 4.2 Brand Assets

3. Please provide a Google Drive link with your brand assets with public access to anyone with a link (logos, crests, brand guidelines, etc.).
4. Do you have high-resolution logo files in PNG format with transparent backgrounds?
5. Do you have official brand guidelines, including color codes, font preferences, and brand style guides?

Inspect all accessible materials.

Identify:

- Logos and variations.
- Brand colors.
- Typography.
- Brand guidelines.
- Photography.
- Icons.
- Illustrations.
- Documents and other relevant assets.
- Reusable design components.

Do not invent official brand specifications when the supplied materials do not contain them.

## 4.3 Contact Information

6. What is your email address? We'll use this to contact you about your website redesign request.

Use the address only for project communication where appropriate.

Never expose private contact information in public website content unless the client explicitly intends it to be public.

## 4.4 Existing Website

7. What is your website URL? Please provide a link to your current website so we can review it before starting the redesign.

Inspect the complete existing website.

Identify:

- Existing pages.
- Navigation structure.
- Important content.
- Existing features.
- Valuable member resources.
- Outdated or redundant material.
- Design problems.
- Usability problems.
- Mobile issues.

Do not assume that an old-looking section is unnecessary.

## 4.5 Wild Apricot

8. What is your Wild Apricot ID? (optional; if you have no WA account or do not know it, leave blank.)

Treat this information as confidential.

The Wild Apricot ID must never appear in publicly rendered HTML, CSS, JavaScript, URLs, or visible website content.

Use it only for authorized internal implementation tasks.

## 4.6 Audience and User Needs

9. Who most needs this website, and what are they trying to accomplish?
10. What is the primary action you want a brand-new visitor to take first?
11. What is the number one shortcut or piece of information returning members look for fastest?

Identify:

- Primary audiences.
- Secondary audiences.
- Visitor goals.
- Member goals.
- Staff goals.
- Most important user journeys.
- Primary and secondary calls to action.

## 4.7 Website Goals

12. What is your primary goal for the new website: more members, brand awareness, or a better member experience?
13. How are you currently measuring the success of your website, and what specific metrics do you hope this redesign will improve?

Translate these answers into measurable design objectives where sufficient information exists.

Do not invent numerical targets.

## 4.8 Existing Features and Workflows

14. Looking at your current site, what features, content, or tools do your members rely on most heavily, and what is currently dead weight?
15. What features of your current website are the most utilized by your staff or board members?

Preserve important member and staff workflows.

Do not remove existing functionality without evidence and appropriate approval.

## 4.9 Project Constraints

16. Is there a hard deadline driving this redesign, and what is your anticipated budget range for this project?

Use the deadline and budget to guide project prioritization.

## 4.10 Design Preferences

17. Are you happy to use free stock images for your website? (Yes/No)
18. Do you have any websites for design inspiration?

Inspect supplied design references when available.

References should inspire visual decisions, not be copied directly.

---

# 5. Requirement Intelligence & Extraction

After intake, the Main Orchestrator must analyze all supplied information before implementation begins.

Generate the following project documents.

## 5.1 website_requirements.md

This is the primary project requirements document.

Include:

- Organization profile.
- Mission and positioning.
- Brand identity.
- Target audiences.
- User needs.
- Primary and secondary user journeys.
- Website goals.
- Primary and secondary CTAs.
- Existing website findings.
- Important existing functionality.
- Content that should be preserved.
- Content requiring review.
- Client-provided assets and components.
- Design references.
- Technical requirements.
- Wild Apricot constraints.
- Project deadline.
- Budget constraints, when relevant.
- Missing information.
- Unresolved questions.

## 5.2 brand_asset_inventory.md

This document is mandatory whenever the client provides Google Drive materials.

Include:

- Drive folder link.
- Access status.
- Files inspected.
- File categories.
- Official logos.
- Approved brand colors.
- Typography and fonts.
- Photography.
- Icons and illustrations.
- Reusable UI components.
- Design files.
- Documents and guidelines.
- Intended use of each relevant asset.
- Asset-to-page mapping.
- Missing or inaccessible materials.
- Licensing or usage uncertainties.

Distinguish between:

- Official client-provided assets.
- Existing website assets.
- External stock assets.
- Newly created assets.

Do not silently replace an official client asset with a different image or graphic.

## 5.3 website_sitemap.md

Define the complete website architecture.

Include:

- Every required page.
- Page hierarchy.
- Navigation structure.
- Page purpose.
- Major sections.
- Relevant internal links.
- Footer links.

Do not begin parallel page development until the sitemap is approved internally by the Main Orchestrator.

## 5.4 master_content_manifest.md

This document is mandatory and serves as the single source of truth for all five designs.

For every page, document:

- Page ID.
- Page title.
- Page purpose.
- Section IDs.
- Section order.
- All required text and information.
- Images and assets.
- Links.
- CTA labels and destinations.
- Functional requirements.
- Shared components.
- Content status.
- Missing or unconfirmed information.

Every page and section must have a stable identifier.

Example:

```yaml
page_id: membership
title: Membership

sections:
  - section_id: membership_intro
    required: true

  - section_id: membership_benefits
    required: true

  - section_id: membership_types
    required: true

  - section_id: membership_cta
    required: true
```

The manifest must represent the actual approved project requirements.

It must not contain invented information.

---

# 6. Mandatory Content & Feature Parity Enforcement

This is one of the most important requirements of the entire Skill.

**All five designs must contain exactly the same website information and functionality.**

A design may change how information is presented, but it must never change what information is available.

## 6.1 One Source of Truth

All five designs must be generated from the same:

- Master content manifest.
- Sitemap.
- Page structure.
- Content data.
- Asset inventory.
- Functionality specification.

Do not create five separate content databases or independent page structures.

Prefer shared content components and data-driven rendering where practical.

## 6.2 Forbidden Differences

The following differences are prohibited:

- A page existing in one design but missing from another.
- A section existing in one design but missing from another.
- Missing paragraphs or information.
- Missing programs, services, or membership details.
- Missing images or documents.
- Missing CTA buttons.
- Missing navigation destinations.
- Missing links.
- Missing forms or functional elements.
- Different information about the organization.
- Different user journeys.
- Shortened or placeholder content in one design when complete content exists in another.

A visually simpler design is not allowed to contain less information.

## 6.3 Allowed Differences

The following may differ between designs:

- Layout.
- Typography.
- Colors.
- Spacing.
- Section composition.
- Card design.
- Image presentation.
- Navigation appearance.
- Button styling.
- Visual hierarchy.
- Decorative elements.
- Responsive layout strategy.

Example:

Design 1 may present membership benefits as a card grid.

Design 2 may present the same benefits as an editorial list.

Both must contain every benefit and its complete information.

## 6.4 Automated Parity Validation

Before deployment, compare all five themes against the master manifest.

Validate:

| Check | Requirement |
|---|---|
| Page parity | Identical page inventory |
| Section parity | Every required section exists |
| Content parity | No missing information |
| Asset parity | Required assets are present |
| CTA parity | All required actions exist |
| Navigation parity | All destinations remain accessible |
| Feature parity | Equivalent functionality |
| Link parity | Equivalent destinations |
| Theme switching | Content remains unchanged |
| Responsive parity | All themes work across screen sizes |

Use stable page IDs and section IDs to make automated comparison possible.

Where possible, compare rendered content and underlying structured data.

A visual inspection alone is insufficient.

## 6.5 Failure Policy

If any theme fails parity validation:

1. Mark the parity test as FAIL.
2. Identify the exact missing page, section, content, asset, or feature.
3. Send the issue to the relevant Page Supervisor.
4. Have the Coding Agent correct it.
5. Run the parity validation again.
6. Repeat until all five themes pass.

**Firebase deployment must not proceed while mandatory content or feature parity failures remain unresolved.**

If the client has not supplied particular information, record it as missing in the manifest.

Handle that missing information consistently across all five themes.

Never fill the gap with fabricated content.

---

# 7. Reference Research & Design Direction

The Main Orchestrator must inspect relevant design references before defining the visual system.

Use references from:

- The client's supplied websites.
- The client's existing website.
- Modern organizational websites.
- Nonprofit organizations.
- Professional associations.
- Public institutions.
- Membership organizations.
- Editorial websites.
- High-quality modern corporate websites.
- The curated 100-site benchmark library in Section 8.

## 7.1 Reference Priority

The client's explicit answers and supplied materials always take priority over reference websites.

References are used to improve visual execution, not to redefine the organization's identity.

For example:

- A reference may inspire a navigation pattern.
- A reference may demonstrate a strong editorial layout.
- A reference may provide ideas for cards, grids, typography, or interactions.
- A reference may inspire a more effective content hierarchy.

However, do not import an unrelated organization's identity, colors, messaging, content, or functionality.

## 7.2 Reference Extraction & Remixing Protocol

Do not clone a reference website.

Instead:

1. Identify the strongest visual patterns.
2. Analyze layout and composition.
3. Study typography.
4. Study navigation.
5. Study color systems.
6. Study component patterns.
7. Study content hierarchy.
8. Study useful interactions.
9. Compare patterns with the client's requirements.
10. Combine suitable patterns from different references.
11. Create an original design system appropriate for the organization.

Avoid producing five superficial variations of one layout.

The five directions must be visually and structurally distinguishable.

## 7.3 Reference Selection

Do not use all 100 websites indiscriminately.

Select relevant references based on:

- Client industry.
- Organization type.
- Audience.
- Brand identity.
- Website goals.
- Required functionality.
- Desired visual direction.

Inspect actual websites before using them.

The descriptions in the curated library are research starting points, not guaranteed statements about current website functionality or design.

If a site is unavailable, outdated, materially changed, or irrelevant, select another reference.

Do not reproduce a feature merely because it is mentioned in a reference description.

---

# 8. Curated Reference Library — 100 Modern Benchmark Websites

The following 100 websites are the permanent reference library for this Skill.

They are intended as sources of modern visual inspiration, including:

- Contemporary typography.
- Refined grids.
- Modern navigation.
- Micro-interactions.
- Clean cards.
- Polished visual hierarchy.
- Responsive layouts.
- Professional information architecture.
- Modern organizational branding.
- Membership-oriented user experiences.

Use them selectively according to the client's requirements.

Do not let these references override client instructions or supplied brand assets.

## Category A: Modern Public Safety, First Responders & Tactical Leadership (1–20)

1. **Police Association of Ontario (PAO):** https://www.pao.ca — Clean modern Canadian public-safety UI, clear hero messaging, bold typography.
2. **Toronto Police Association (TPA):** https://www.tpa.ca — Contemporary redesign with high-contrast utility bar, modern member login, and card-based news feed.
3. **Police Federation of England and Wales:** https://www.polfed.org — Modern UK public-sector digital design standard; clean "Know Your Rights" interactive card grid.
4. **Australian Federal Police Association (AFPA):** https://afpa.org.au — Dark-mode slate styling, floating priority alert banner, razor-sharp modern typography.
5. **Major Cities Chiefs Association (MCCA):** https://majorcitieschiefs.com — Ultra-clean executive grid, minimal navigation, modern white-space hierarchy.
6. **Badge of Life Canada:** https://badgeoflifecanada.org — Modern healthcare/support cards, accessible peer support intake flow.
7. **Police Care UK:** https://www.policecare.org.uk — Fresh, human-centric visual design, gentle pastel accent cards, clear emergency pathway.
8. **Canadian Police Association (CPA):** https://www.cpa-acp.ca — Polished civic layout, clean bilingual toggle, modern resolution matrix.
9. **Ontario Provincial Police Association (OPPA):** https://www.oppa.ca — Contemporary family and retiree support hub with slide-out resource drawers.
10. **Calgary Police Association:** https://www.backtheblue.ca — Bold high-impact civic advocacy layout with prominent member portal sign-in.
11. **International Association of Fire Fighters (IAFF):** https://www.iaff.org — Video hero integration, bold modern red/navy accents, bargaining status tracker.
12. **Toronto Fire Fighters' Association (Local 3888):** https://www.torontofirefighters.org — Sleek fraternal events calendar, charity golf showcases, and dark-themed footer.
13. **Ontario Association of Chiefs of Police (OACP):** https://www.oacp.ca — Modern executive conference layout with clean countdown widgets.
14. **Scottish Police Federation:** https://spf.org.uk — Modern minimalist Scottish civic styling with circular icon-tile navigation.
15. **California Peace Officers' Association (CPOA):** https://cpoa.org — Modern card-based training catalog, clean filters, contemporary typography.
16. **National Association of Police Organizations (NAPO):** https://www.napo.org — Clean legislative ticker and high-contrast legal defense cards.
17. **CACP (Canadian Chiefs of Police):** https://www.cacp.ca — Modernized policy repository with instant tag-based filtering.
18. **RCMP Veterans' Association:** https://rcmpva.org — Respectful modern heritage layout, dignified in-memoriam notices and pension links.
19. **Dubai Police Official Portal:** https://www.dubaipolice.gov.ae — Futuristic civic UI, smart service cards, dark-mode aesthetics, bilingual navigation, and digital service layouts.
20. **FirstNet (AT&T First Responder Network):** https://www.firstnet.com — Public-safety enterprise UI, dark-mode cards, clean hero metrics.

## Category B: Modern Labour Unions & Crown Bargaining Collectives (21–40)

21. **AMAPCEO (Ontario Crown Professionals):** https://amapceo.on.ca — Collective bargaining UI, interactive contract search and workplace advisor structure.
22. **FDA Senior Civil Servants (UK):** https://www.fda.org.uk — Editorial sophistication tailored for senior managers, high-readability serif/sans pairings.
23. **BCGEU (British Columbia Public Service):** https://www.bcgeu.ca — Contemporary progressive typography, interactive campaign timelines, clean card elevations.
24. **PIPSC (Public Service Professionals):** https://pipsc.ca — Multi-group bargaining selector and side-by-side contract comparison layouts.
25. **AUPE (Alberta Union of Provincial Employees):** https://www.aupe.org — Crisp modern cards, clean typography, steward contact locator.
26. **CAPE / ACEP (Canadian Professional Employees):** https://www.acep-cape.ca — Minimal bilingual interface with confidential legal advice request patterns.
27. **Society of United Professionals (Local 160):** https://www.thesociety.ca — Corporate-level executive aesthetic with high-contrast governance tiles.
28. **United Nurses of Alberta (UNA):** https://www.una.ca — Clean contract negotiation status presentation, mobile-first quick navigation tools.
29. **Ontario Nurses' Association (ONA):** https://www.ona.org — Fresh healthcare/public-sector aesthetic with modern information tools.
30. **CUPE National:** https://cupe.ca — High-impact modern union layout with bold headlines and interactive news cards.
31. **Public Service Alliance of Canada (PSAC):** https://psacunion.ca — Dynamic bargaining updates and clear status indicators.
32. **OPSEU / SEFPO:** https://opseu.org — Modernized high-density portal with sector-specific quick navigators.
33. **ETFO (Elementary Teachers of Ontario):** https://www.etfo.ca — Modern resource library with PDF preview patterns.
34. **FAA Managers Association:** https://faama.org — Executive leadership conference registration and member dues portal.
35. **Federal Managers Association (FMA):** https://fedmanagers.org — Public-sector leadership identity with clean newsletter archives.
36. **European Public Service Union (EPSU):** https://www.epsu.org — Scandinavian-inspired minimal layout, crisp white-space, policy brief cards.
37. **TUC (Trades Union Congress UK):** https://www.tuc.org.uk — Union digital experience with worker-rights information architecture.
38. **AFL-CIO:** https://aflcio.org — Bold typography, dynamic high-contrast imagery, and campaign-oriented layouts.
39. **Prospect Union (UK):** https://prospect.org.uk — Clean, tech-forward union design tailored for professional and technical managers.
40. **Bectu (UK Media & Entertainment Union):** https://bectu.org.uk — Modern card design, clear rate-card downloads, and union resource patterns.

## Category C: Modern Professional Colleges, Law Societies & Regulatory Bodies (41–60)

41. **Law Society of Ontario (LSO):** https://lso.ca — Institutional gravitas, clean white-space, intuitive portal gateways.
42. **Canadian Bar Association (CBA):** https://www.cba.org — Professional development hub with clean committee workspaces.
43. **CPA Ontario (Chartered Professional Accountants):** https://www.cpaontario.ca — Premium corporate aesthetic, crisp dark navy tones, professional dashboard entry.
44. **College of Physicians and Surgeons of Ontario (CPSO):** https://www.cpso.on.ca — Accessible modern layout with search-first information architecture.
45. **Professional Engineers Ontario (PEO):** https://www.peo.on.ca — Structured governance and digital council information architecture.
46. **Ontario College of Teachers:** https://www.oct.ca — Public versus registered-member navigation.
47. **Chartered Institute of Personnel and Development (CIPD UK):** https://www.cipd.org — Modern management layout with research-oriented tools.
48. **American Bar Association (ABA):** https://www.americanbar.org — Mega-navigation and professional member resources.
49. **Ontario Association of Architects (OAA):** https://oaa.on.ca — Architectural minimalism, refined typography, high-end visual polish.
50. **Institute of Corporate Directors (ICD Canada):** https://www.icd.ca — Executive boardroom aesthetic with sleek briefing cards.
51. **Canadian Medical Association (CMA):** https://www.cma.ca — Human-centered medical advocacy and modern wellness information.
52. **Human Resources Professionals Association (HRPA):** https://www.hrpa.ca — Executive networking interface with certification pathways.
53. **British Medical Association (BMA):** https://www.bma.org.uk — Professional association and trade union information architecture.
54. **New York State Bar Association (NYSBA):** https://nysba.org — Section and committee directories with modern event registration patterns.
55. **Royal Architectural Institute of Canada (RAIC):** https://raic.org — Sophisticated editorial style with full-width photography treatments.
56. **Engineers Canada:** https://engineerscanada.ca — Federation portal with searchable policy information.
57. **Bar Council of England and Wales:** https://www.barcouncil.org.uk — Barrister governance and professional guidance.
58. **Royal College of Dental Surgeons of Ontario (RCDSO):** https://www.rcdso.org — Approachable professional palette with modern practice advisories.
59. **Canadian Institute of Planners:** https://www.cip-icu.ca — Urban planning layout with award and professional content.
60. **CPA Canada Member Hub:** https://www.cpacanada.ca — Professional account and continuing education experience.

## Category D: Modern Member Management, Association CMS & Think Tanks (61–80)

61. **WildApricot Modern Showcase (Personify):** https://www.wildapricot.com/customers/ — Best-practice responsive layouts built directly on WildApricot.
62. **ASAE (Center for Association Leadership):** https://www.asaecenter.org — Association management and leadership news.
63. **CSAE (Canadian Society of Association Executives):** https://csae.com — Association leadership hub with peer networking patterns.
64. **National Association of Corporate Directors (NACD):** https://www.nacdonline.org — Executive briefing cards and governance portal patterns.
65. **Brookings Institution:** https://www.brookings.edu — Editorial typography and readable research publications.
66. **Chatham House:** https://www.chathamhouse.org — Sophisticated dark/light contrast and issue-based content navigation.
67. **The Conference Board of Canada:** https://www.conferenceboard.ca — Economic research cards and direct publication downloads.
68. **C.D. Howe Institute:** https://www.cdhowe.org — Policy memo cards and executive research content.
69. **Fraser Institute:** https://www.fraserinstitute.org — Data visualization, infographics, and educational programs.
70. **Institute for Public Policy Research (IPPR UK):** https://www.ippr.org — Modern think tank design with bold contemporary typography.
71. **Royal United Services Institute (RUSI):** https://rusi.org — Defense and security research with event-oriented layouts.
72. **International Institute for Strategic Studies (IISS):** https://www.iiss.org — Authoritative security design with modern publication shelves.
73. **Rotary International:** https://www.rotary.org — Fellowship, club discovery, and event information architecture.
74. **Toastmasters International:** https://www.toastmasters.org — Educational pathways and member-service navigation.
75. **Mensa International:** https://www.mensa.org — Member society identity and verification-oriented navigation.
76. **Royal Canadian Legion:** https://www.legion.ca — Member resources, veteran assistance, and remembrance content.
77. **Veterans Affairs Canada:** https://www.veterans.gc.ca — Accessible government UI with transition services and support information.
78. **Army Benevolent Fund (UK):** https://armybenevolentfund.org — Charity fellowship and emergency support CTA patterns.
79. **City of Toronto Official Portal:** https://www.toronto.ca — Civic information architecture and search-oriented navigation.
80. **Toronto Police Service Official Portal:** https://www.tps.ca — Police agency web presence with divisional directory and leadership information.

## Category E: Modern Prestigious Clubs, Executive Guilds & Elite Alumni (81–100)

81. **The Albany Club (Toronto):** https://albanyclub.ca — Heritage club design with dining and private-room reservation patterns.
82. **The National Club (Toronto):** https://thenationalclub.com — Institutional elegance with photo gallery treatments.
83. **The University Club of Toronto:** https://universitycluboftoronto.com — Heritage preservation and member event schedules.
84. **Royal Canadian Military Institute (RCMI):** https://www.rcmi.org — Military heritage, library archives, and event information.
85. **Harvard Alumni Association:** https://alumni.harvard.edu — Alumni experience with directory and reunion information.
86. **Oxford Alumni Network:** https://www.alumni.ox.ac.uk — Editorial storytelling and member benefits.
87. **University of Toronto Alumni:** https://alumni.utoronto.ca — Canadian alumni portal with mentorship content.
88. **The Cambridge Union:** https://cus.org — Historic debating society with speaker and event information.
89. **Directors UK:** https://directors.uk.com — Creative guild and union with advocacy and resource information.
90. **Writers Guild of Canada (WGC):** https://www.wgc.ca — Collective agreement repository and member information.
91. **ACTRA National:** https://www.actra.ca — Professional union portal with benefit and retirement information.
92. **Ontario Police Memorial Foundation:** https://www.ceremonyofremembrance.ca — Remembrance ceremony and honour-roll presentation.
93. **Canadian Police Memorial Ride to Remember:** https://www.ride2remember.com — Charity event, registration, and sponsor presentation.
94. **Governance Institute of Australia:** https://www.governanceinstitute.com.au — Executive governance education and report downloads.
95. **Toronto Public Library:** https://www.torontopubliclibrary.ca — Search UX and digital resource reservation patterns.
96. **International Police Association (IPA):** https://www.ipa-international.org — Global police fellowship and member information.
97. **Soho House:** https://www.sohohouse.com — Private member club digital aesthetics and mobile-friendly reservations.
98. **The Conduit (London):** https://theconduit.com — Social-impact private club layout with events and fellowship programs.
99. **Core Club (New York / Milan):** https://thecoreclub.com — Luxury executive club UI with high-contrast typography and minimalist layout.
100. **The Wing / Chief (Executive Network):** https://chief.com — Executive network design with bold typography and membership tiers.

---

# 9. The Five Mandatory Design Directions

Create five complete visual design systems.

Each must apply to every page.

## Design 01 — Institutional / Civic Authority

Characteristics:

- Strong organizational identity.
- Clear hierarchy.
- Structured layouts.
- Professional typography.
- Trustworthy visual language.
- Restrained colors.
- Strong accessibility and readability.

Suitable for organizations that prioritize authority, credibility, and public trust.

## Design 02 — Modern Member Hub

Characteristics:

- User-oriented navigation.
- Clear action buttons.
- Practical information architecture.
- Member resources.
- Easy access to frequently used information.
- Modern cards and content groupings.
- Strong usability.

Suitable for membership organizations and associations.

## Design 03 — Editorial / Heritage

Characteristics:

- Editorial typography.
- Strong storytelling.
- Large photographic compositions.
- Magazine-inspired layouts.
- Rich content presentation.
- Visual emphasis on organizational history and identity.

Suitable for organizations with strong heritage, history, or educational content.

## Design 04 — Modern Vanguard

Characteristics:

- Contemporary layouts.
- Bold typography.
- Distinctive compositions.
- More expressive visual hierarchy.
- Creative use of imagery.
- Modern interactions.
- Confident visual identity.

Suitable for organizations seeking a more distinctive and contemporary appearance.

## Design 05 — Premium Minimalist

Characteristics:

- Refined typography.
- Generous whitespace.
- Restrained color palette.
- Precise alignment.
- Minimal decoration.
- High-quality imagery.
- Elegant interactions.
- Strong attention to detail.

Suitable for organizations seeking a sophisticated, polished appearance.

## 9.1 Design Independence

Each design must have its own:

- Color system.
- Typography system.
- Spacing scale.
- Layout principles.
- Component styling.
- Button system.
- Card system.
- Header and navigation appearance.
- Footer appearance.
- Image treatment.
- Responsive behavior.

However, all five must preserve the same content and functionality.

## 9.2 Client Brand Integration

The five designs must respect the client's brand identity.

They may interpret the brand differently through layout, typography, composition, and visual hierarchy.

They must not contradict official brand guidelines.

If the client provides strict brand guidelines, all five directions must remain within those guidelines while still being visually distinct.

---

# 10. Shared Website Architecture

The five themes must be implemented as one website with a shared structure.

Do not create five independent websites.

Recommended architecture:

```text
website/
│
├── index.html
├── pages/
│   ├── about.html
│   ├── membership.html
│   ├── programs.html
│   └── contact.html
│
├── assets/
│   ├── client/
│   ├── images/
│   ├── icons/
│   └── fonts/
│
├── styles/
│   ├── base.css
│   ├── layout.css
│   ├── components.css
│   ├── responsive.css
│   └── themes/
│       ├── design-01.css
│       ├── design-02.css
│       ├── design-03.css
│       ├── design-04.css
│       └── design-05.css
│
├── scripts/
│   ├── main.js
│   └── theme-switcher.js
│
└── project/
    ├── website_requirements.md
    ├── brand_asset_inventory.md
    ├── website_sitemap.md
    └── master_content_manifest.md
```

This is a recommended structure, not an inflexible requirement.

Adapt it to the actual project.

## 10.1 Theme Switching

The theme selector must change the global visual theme without changing the website's content.

For example:

```html
<html data-theme="design-01">
```

Switching themes:

```javascript
document.documentElement.dataset.theme = "design-03";
```

Use CSS variables and shared components wherever practical.

The selector must:

- Provide access to all five themes.
- Work across all pages.
- Preserve the current page when switching.
- Preserve content.
- Preserve navigation.
- Avoid page reloads when practical.
- Clearly identify the active design.
- Work on desktop and mobile.

## 10.2 Preview-Only Default

By default, the theme selector is available only in the Firebase preview environment.

It is intended for client review and design selection.

It must not automatically become part of the final public Wild Apricot website.

After the client selects a preferred direction, prepare the selected theme for final implementation.

If the client explicitly requests a public-facing theme selector, the Main Orchestrator may enable it after evaluating compatibility and confirming the requirement.

---

# 11. Multi-Page Website Implementation

The output must be a complete working website.

Do not deliver only:

- Screenshots.
- Static mockups.
- Figma-like presentations.
- A single homepage.
- Nonfunctional page previews.
- Placeholder links presented as working functionality.

Every page in the approved sitemap must be implemented.

## 11.1 Page Implementation Workflow

Each page follows this process.

**Phase 1 — Discovery**

The Page Supervisor reviews:

- Page requirements.
- Relevant content manifest entries.
- Required client-provided assets.
- Shared components.
- Links and CTAs.
- Responsive requirements.
- Technical constraints.

**Phase 2 — Planning**

The Supervisor creates a concise implementation plan.

**Phase 3 — Implementation**

The Coding Agent implements the page using the shared website architecture and all five themes.

**Phase 4 — Supervisor Review**

The Supervisor checks:

- Content completeness.
- Correct use of shared components.
- Visual consistency.
- Functionality.
- Responsive behavior.
- Compliance with requirements.

**Phase 5 — Independent QA**

The QA Agent tests the actual rendered page.

**Phase 6 — Approval**

The Main Orchestrator reviews the QA report and approves the page or requests corrections.

## 11.2 Parallel Development

Page teams may work in parallel when their tasks do not conflict.

The Main Orchestrator owns all shared elements:

- Global CSS.
- Design tokens.
- Shared components.
- Navigation.
- Header.
- Footer.
- Theme selector.
- Global scripts.
- Shared content architecture.

Page agents must not independently modify shared systems without coordination.

After any shared component change, identify affected pages and run regression tests.

---

# 12. Visual and Technical Quality Standards

All five designs must meet professional production standards.

## 12.1 Visual Quality

Check:

- Layout.
- Alignment.
- Typography.
- Spacing.
- Colors.
- Contrast.
- Image quality.
- Image cropping.
- Component consistency.
- Visual hierarchy.
- Button styling.
- Navigation.
- Footer.
- Hover and focus states.

Avoid generic template-like results.

Each design should feel intentionally art-directed.

Use client-provided design assets and components where applicable.

## 12.2 Responsive Quality

Test at minimum:

- Desktop.
- Tablet.
- Mobile.

Check:

- Navigation behavior.
- Text wrapping.
- Image scaling.
- Column stacking.
- Overflow.
- Horizontal scrolling.
- Touch-friendly controls.
- Spacing.
- Readability.

All five themes must be checked independently at relevant viewport sizes.

## 12.3 Functional Quality

Test:

- Internal navigation.
- External links.
- CTA buttons.
- Theme switching.
- Forms where implemented.
- Interactive components.
- Page loading.
- Asset loading.
- Error states.

Do not create fake success messages or simulate real backend operations that do not exist.

---

# 13. Wild Apricot Compatibility Requirements

Wild Apricot is the intended implementation environment.

The Firebase website is a complete preview and design-validation environment, not a replacement backend.

All final website code must be designed with Wild Apricot compatibility in mind.

## 13.1 General Rules

Prefer:

- Clean HTML.
- Maintainable CSS.
- Scoped styles.
- Simple JavaScript.
- Reusable components.
- Responsive layouts.
- Native Wild Apricot gadgets and widgets where applicable.
- Standard browser capabilities.

Maintain a responsive 12-column grid where appropriate.

Avoid:

- Complex client-side applications.
- 3D or WebGL implementations.
- Unnecessary animation frameworks.
- Nonstandard dynamic backends.
- Unsupported server dependencies.
- Firebase-specific frontend functionality.
- Excessive JavaScript.
- Unmaintainable CSS overrides.

Firebase must be used for hosting and preview delivery, not as a dependency for the final Wild Apricot implementation.

## 13.2 Preserve Existing Business Logic

Do not independently redesign or replace:

- Membership authentication.
- Registration workflows.
- Member permissions.
- Payment logic.
- Donation logic.
- Event registration.
- Existing forms.
- Account functionality.
- Administrative workflows.

Use existing Wild Apricot functionality where required.

Do not create a fake replacement for an existing backend feature.

If a function cannot be reproduced safely, report the limitation and propose a compatible alternative.

## 13.3 Administrative Maintainability

The resulting implementation should be understandable and manageable by organization administrators.

Avoid unnecessary complexity.

Do not make routine content changes dependent on complicated custom scripts.

## 13.4 Public and Private Information

Never expose internal Wild Apricot identifiers or credentials.

Keep confidential project information out of public code and visible content.

---

# 14. Firebase Hosting & Preview Deployment

After implementation and mandatory QA, deploy the complete website to Firebase Hosting.

The Firebase preview must include:

- Every approved page.
- All five design themes.
- The global theme selector.
- All required content.
- Shared navigation.
- Working internal links.
- Required client-provided assets.
- Responsive layouts.

Firebase is the preview destination.

It is not permission to publish changes to the organization's production Wild Apricot website.

## 14.1 Deployment Requirements

Before deployment:

1. Verify the sitemap.
2. Verify all pages.
3. Verify all five themes.
4. Run content parity checks.
5. Run feature parity checks.
6. Check all required assets.
7. Check internal navigation.
8. Run responsive QA.
9. Resolve critical errors.
10. Confirm the preview is ready.

Deploy using the project's existing Firebase configuration and authorized deployment tools.

Do not invent project IDs, credentials, or deployment configuration.

Do not expose Firebase credentials or private configuration.

## 14.2 Post-Deployment Smoke Test

After deployment:

- Open the deployed website.
- Test every page.
- Switch between all five themes.
- Verify the current page is preserved.
- Verify content remains unchanged.
- Test internal navigation.
- Test important interactions.
- Check mobile rendering.
- Check for missing assets.
- Check for browser errors where available.

A successful deployment command alone does not prove that the website works.

---

# 15. Final Client Review

The client should receive one Firebase preview URL containing the complete website and all five themes.

The default workflow is:

1. Client opens the preview.
2. Client navigates through the complete website.
3. Client switches between the five visual directions.
4. Client compares the designs.
5. Client selects a preferred design.
6. Client provides modification requests.
7. The team implements approved corrections.
8. Final QA is performed.

The five designs must remain content-identical throughout this process.

Do not create separate preview URLs for each design unless explicitly required.

---

# 16. Slack Build Integration & Delivery

Preserve the existing Slack Build workflow and its established integration wherever possible.

Use the existing Slack delivery mechanism, including `slack_upload.js` when available.

Do not replace the existing workflow with an unrelated delivery system.

The new website deliverable changes the payload from screenshot-based delivery to complete website delivery.

## 16.1 Slack Delivery Content

The Slack delivery should include:

- Organization or project name.
- Firebase preview URL.
- Short project summary.
- List of implemented pages.
- The five available design directions.
- Important implementation notes.
- Outstanding limitations, if any.
- Relevant project files or artifacts when supported.

Provide the actual working preview URL.

Do not send a link that has not been verified.

## 16.2 Context Handoff

Preserve the existing Slack Build context-handoff behavior.

Provide useful operational project context, including:

- Client requirements.
- Website sitemap.
- Master content manifest.
- Brand asset inventory.
- Relevant Google Drive materials used.
- Selected design direction, if already chosen.
- Implementation status.
- QA results.
- Outstanding issues.
- Firebase preview URL.
- Relevant project artifacts.

Do not include secrets, credentials, private tokens, or hidden internal reasoning.

Use a concise operational summary rather than attempting to export private reasoning traces.

## 16.3 Failure Handling

If Slack delivery fails:

- Do not claim successful delivery.
- Report the failure.
- Preserve the deployed Firebase preview.
- Provide the verified preview URL directly in the current conversation.
- Explain what remains to be delivered through Slack.

---

# 17. Security, Authentication & Human Approval

Never bypass:

- CAPTCHA.
- Two-factor authentication.
- OTP verification.
- Email verification.
- SMS verification.
- Login approval.
- Security confirmations.

If any such requirement appears, stop and request human assistance.

Never expose:

- Passwords.
- API keys.
- Access tokens.
- Private credentials.
- Internal identifiers.
- Confidential member information.

Firebase preview deployment is permitted as part of the approved project workflow.

However, do not publish to the production Wild Apricot website, change production domains, modify live business logic, or perform destructive operations without explicit human approval.

---

# 18. Project Files & Required Deliverables

Maintain clear project documentation.

Recommended deliverables:

```text
project/
│
├── website/
│   ├── complete multi-page website
│   ├── all five themes
│   ├── shared components
│   ├── client-provided assets
│   ├── images
│   └── scripts
│
├── documentation/
│   ├── website_requirements.md
│   ├── brand_asset_inventory.md
│   ├── website_sitemap.md
│   ├── master_content_manifest.md
│   ├── design_systems.md
│   ├── implementation_notes.md
│   └── deployment_notes.md
│
├── qa/
│   ├── page_qa_reports/
│   ├── responsive_qa.md
│   ├── content_parity_report.md
│   ├── feature_parity_report.md
│   └── final_qa_report.md
│
└── delivery/
    ├── firebase_preview_url.md
    └── slack_delivery_summary.md
```

Adapt the file structure to the actual project and available tools.

Do not create empty documentation merely to satisfy a folder structure.

---

# 19. Final Quality Gate

The Main Orchestrator must verify every item before declaring the project complete.

## Client Requirements & Brand Assets

- [ ] Client questionnaire analyzed.
- [ ] Client instructions treated as the primary source of truth.
- [ ] Google Drive folder inspected when supplied.
- [ ] Relevant Drive files reviewed.
- [ ] Reusable client-provided components inspected and used where appropriate.
- [ ] Brand asset inventory completed.
- [ ] Official brand guidelines respected.
- [ ] Existing website reviewed.
- [ ] Client-provided references reviewed.
- [ ] Curated reference library considered selectively.

## Content & Structure

- [ ] Website requirements completed.
- [ ] Sitemap completed.
- [ ] Master content manifest completed.
- [ ] All required pages implemented.
- [ ] All required sections implemented.
- [ ] No invented information.
- [ ] No unapproved content removal.

## Five Design Systems

- [ ] Five genuinely distinct designs implemented.
- [ ] Each design applied to every page.
- [ ] Each design has a complete visual system.
- [ ] Each design respects client brand requirements.
- [ ] Global theme selector works.
- [ ] Switching themes preserves the current page.
- [ ] Switching themes does not change content.

## Content & Feature Parity

- [ ] All five designs contain the same pages.
- [ ] All five designs contain the same sections.
- [ ] All five designs contain the same information.
- [ ] All five designs contain the same required assets.
- [ ] All five designs contain the same CTAs.
- [ ] All five designs preserve the same navigation destinations.
- [ ] All five designs preserve required functionality.
- [ ] Automated parity validation passed.

## Quality Assurance

- [ ] Every page independently reviewed.
- [ ] All five themes tested.
- [ ] Desktop QA passed.
- [ ] Tablet QA passed.
- [ ] Mobile QA passed.
- [ ] Links tested.
- [ ] Interactions tested.
- [ ] Assets verified.
- [ ] Critical errors resolved.
- [ ] Independent QA approved.

## Compatibility & Deployment

- [ ] Wild Apricot compatibility considered.
- [ ] Existing business logic preserved.
- [ ] No confidential identifiers exposed.
- [ ] Firebase deployment completed.
- [ ] Deployed website opened and tested.
- [ ] All pages verified online.
- [ ] All five themes verified online.
- [ ] Post-deployment smoke test passed.

## Delivery

- [ ] Firebase preview URL verified.
- [ ] Project documentation prepared.
- [ ] Slack Build workflow executed.
- [ ] Delivery status reported accurately.
- [ ] Outstanding limitations documented.

**The project must not be marked COMPLETE if any mandatory item remains unresolved.**

---

# 20. Execution Strategy

Follow this sequence for every new client project:

1. Receive and analyze the client intake questionnaire.
2. Identify the client's priorities and explicit requirements.
3. Inspect the supplied Google Drive folder.
4. Review and inventory all relevant client-provided assets and components.
5. Inspect the existing website.
6. Review client-provided design references.
7. Select relevant references from the curated 100-site library.
8. Create `website_requirements.md`.
9. Create `brand_asset_inventory.md`.
10. Create `website_sitemap.md`.
11. Create `master_content_manifest.md`.
12. Define the five visual design directions.
13. Establish shared architecture and design tokens.
14. Create one page team for each required page.
15. Implement pages in parallel where practical.
16. Integrate all pages into one website.
17. Implement all five themes.
18. Run page-level independent QA.
19. Run global content and feature parity validation.
20. Run responsive and functional QA.
21. Deploy the complete preview to Firebase.
22. Perform post-deployment smoke testing.
23. Deliver the preview through the existing Slack Build workflow.
24. Report the final status and any outstanding issues.

---

# 21. Final Operating Rule

The objective is not to create five attractive but inconsistent website concepts.

The objective is to create **one complete, coherent, functional, and content-accurate website that reflects the client's actual requirements and can be experienced through five genuinely different visual design systems.**

Client instructions and supplied brand materials take priority over external inspiration.

Google Drive assets and components must be inspected and used wherever relevant.

The curated reference library exists to improve visual quality, not to replace the client's identity.

Content consistency, functional completeness, technical reliability, and professional visual quality are equally important.

When visual creativity conflicts with content completeness or functional requirements, preserve the content and functionality.

When implementation convenience conflicts with Wild Apricot compatibility, prioritize a maintainable and compatible solution.

When a design looks finished but has not passed independent QA, it is not finished.

**One client. One source of truth. One information architecture. Five visual directions. One complete website.**
