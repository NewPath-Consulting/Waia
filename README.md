# Wild Apricot & Firebase Design Skills Suite

This directory contains a suite of 4 custom AI skills designed for automated website design, migration, redesign, and page editing across **Wild Apricot (WA)** and **Firebase Hosting** environments.

---

## 🛠️ Overview of Skills

| Skill Name | Core Environment | Primary Goal | Target Workflow |
| :--- | :--- | :--- | :--- |
| **`wa-page-editing`** | Wild Apricot | Design Editing | Editing existing pages on Wild Apricot without changing content or backend logic. |
| **`wa-page-population`** | Wild Apricot | Website Migration | Migrating/recreating a client's website (e.g. from Firebase) into Wild Apricot with high visual fidelity. |
| **`wa-page-mockups`** | Firebase Hosting | Complete Redesign | Creating a multi-page website prototype from intake forms with 5 interactive visual themes. |
| **`wa-mockups-editing`** | Firebase Hosting | Design Editing | Editing existing frontend pages & framework components on Firebase-hosted projects. |

---

## 🤝 What All 4 Skills Have in Common

All four skills share a set of core foundational guidelines, structural patterns, and strict quality boundaries:

### 1. Hierarchical Multi-Agent Architecture
Every skill strictly enforces a multi-agent team structure to maintain quality control:
- **Main Orchestrator (`Neon — Low/Medium`):** Coordinates the overall project, enforces global design consistency, manages shared components, and handles integration & final reviews.
- **Page Supervisor (`Hydrogen — Low`):** Manages a specific page from inspection through implementation to QA review.
- **Coding Agent / Design Editor (`Hydrogen — Low`):** Executes targeted HTML, CSS, JavaScript, or framework edits.
- **Independent QA Agent (`Hydrogen — Low/Medium`):** Separately tests rendered output across Desktop, Tablet, and Mobile viewports and provides a strict **PASS/FAIL** report. *(QA never edits source code directly).*

### 2. Strict Project Boundaries & Scope Control
- **Design & Presentation Only:** None of the skills perform backend development, database schema alterations, payment processing logic modification, or authentication workflow builds.
- **Preserve Existing Functionality & Content:** Original text, links, media assets, form behaviors, navigation pathways, and user access levels must be preserved unless explicitly instructed otherwise.
- **No Unintended Publishing:** Work must pass independent QA and Main Orchestrator review, but publishing changes live always requires explicit human approval.

### 3. Verification & Quality Gates
- **Viewport Testing:** Desktop and Mobile responsive rendering are mandatory checks.
- **Regression Checks:** Any modification to shared CSS or global components requires regression testing on affected pages.
- **Strict Escalation:** Coding errors escalate from *Editor → Supervisor → Orchestrator* (with specialists invoked only when necessary).

---

## ⚡ What Makes Each Skill Different

While they share architectural principles, each skill is optimized for a specific target environment and project goal:

```mermaid
flowchart TD
    Start[User Request] --> EnvCheck{Target Environment?}
    
    EnvCheck -->|Wild Apricot| WAEnv{Task Type?}
    EnvCheck -->|Firebase| FBEnv{Task Type?}
    
    WAEnv -->|Edit Existing Page| WAEdit["wa-page-editing<br/>(Targeted WA UI tweaks)"]
    WAEnv -->|Migrate Whole Site| WAPop["wa-page-population<br/>(Visual copy to WA)"]
    
    FBEnv -->|5-Theme Prototype| WAMock["wa-page-mockups<br/>(Intake & 5-Theme Build)"]
    FBEnv -->|Edit Existing Prototype| WAMockEdit["wa-mockups-editing<br/>(React/Next/HTML edits)"]
```

---

### 1. `wa-page-editing`
- **Focus:** Editing existing live pages inside Wild Apricot.
- **Key Characteristics:** 
  - Minimal intervention — designed for small visual tweaks (button styles, spacing adjustments, section layout changes).
  - Respects Wild Apricot platform limitations and existing WA theme styles.
  - Does **not** perform full page redesigns unless specifically requested.

### 2. `wa-page-population`
- **Focus:** Full visual migration from a reference prototype (e.g., Firebase) into Wild Apricot.
- **Key Characteristics:**
  - High-fidelity content & layout recreation.
  - Enforces mandatory public access across all migrated pages (no login gates during migration).
  - Recreates functional UI elements (like logins/portals) as **inert UI placeholders**.
  - Includes an optional **Carbon Expert** agent for complex technical WA workarounds.

### 3. `wa-page-mockups`
- **Focus:** Multi-page redesign generation hosted on Firebase for client review.
- **Key Characteristics:**
  - Operates from client intake forms, Google Drive brand assets, and a curated library of **100 modern benchmark websites**.
  - Generates **5 distinct visual theme directions** (*Institutional*, *Member Hub*, *Editorial*, *Vanguard*, *Minimalist*) for the exact same website structure.
  - Features an interactive **global theme selector** allowing real-time theme switching without content loss (**Parity Enforcement**).
  - Deploys preview links via **Firebase Hosting** and delivers results through **Slack Build** integration.

### 4. `wa-mockups-editing`
- **Focus:** Editing existing codebases in Firebase-hosted web projects.
- **Key Characteristics:**
  - Framework-aware: understands HTML/CSS, React, Next.js, Vue, Angular, and build tools.
  - Preserves project build configuration (`firebase.json`, `package.json`, routes, build pipelines).
  - Focuses on editing component source files cleanly according to framework conventions (CSS modules, props, state).
  - Supports Firebase Hosting preview channels and rollback procedures.

---

## 📁 File Locations

All skill files are located in your Antigravity skills configuration directory:

- 📄 **`wa-page-editing`**: [`~/.gemini/config/skills/wa-page-editing/SKILL.md`](file:///Users/pustikkk/.gemini/config/skills/wa-page-editing/SKILL.md)
- 📄 **`wa-page-population`**: [`~/.gemini/config/skills/wa-page-population/SKILL.md`](file:///Users/pustikkk/.gemini/config/skills/wa-page-population/SKILL.md)
- 📄 **`wa-page-mockups`**: [`~/.gemini/config/skills/wa-page-mockups/SKILL.md`](file:///Users/pustikkk/.gemini/config/skills/wa-page-mockups/SKILL.md)
- 📄 **`wa-mockups-editing`**: [`~/.gemini/config/skills/wa-mockups-editing/SKILL.md`](file:///Users/pustikkk/.gemini/config/skills/wa-mockups-editing/SKILL.md)
