# Project Pulse Dashboard Plan

> **Fallback note:** This is a fallback plan and is **not Planner-authored**. It records the implementation approach and requirements for use if the Planner could not provide the plan.

## Goal

Build a lightweight, polished static Project Pulse dashboard that helps Mona's contributors see which projects are active, who owns them, their status, recent activity, priority or risk, and a short contributor-friendly summary. The dashboard should be responsive, accessible, and straightforward to preview from VS Code.

## Requirements

- Create `app/index.html`, `app/styles.css`, and `app/project-data.json`.
- Use a top-level `projects` array in `app/project-data.json`. Each project must include `name`, `owner`, `status`, `recentActivity`, and `priority`. A short `summary` may be included to support the contributor-friendly overview.
- Render the project information as clear project cards with status badges and readable spacing. Provide visible priority or risk treatment and a polished responsive layout.
- Use semantic HTML and accessible text/contrast; do not rely on color alone to convey status or priority.
- Create `.vscode/launch.json` with the **Run Project Pulse Dashboard** configuration. Serve from `app/` and open `index.html` so the dashboard is shown rather than a directory listing. Set the working directory to `${workspaceFolder}/app`.
- Follow the repository's existing conventions and avoid introducing dependencies unless the available preview mechanism requires them.

## Ordered phases and file assignments

### 1. Confirm requirements and agree on the interface

- **Orchestrator:** Read `.github/project-pulse-brief.md`, coordinate the specialists, and keep file ownership explicit.
- **Designer:** Define the information hierarchy, card layout, status/priority treatments, responsive behavior, accessibility considerations, and stable CSS hooks such as `.dashboard` and `.project-card`.
- **Coder:** Confirm the data shape and the HTML/CSS integration points with Designer before implementation.
- **Output:** Shared design and data contract; no app files need to be changed in this phase.

### 2. Build the dashboard

- **Designer owns `app/styles.css`:** Implement the agreed visual system, responsive layout, project cards, badges, spacing, and focus/contrast treatment.
- **Coder owns `app/project-data.json`:** Create representative project records in a top-level `projects` array, including all required fields and concise contributor-friendly summaries.
- **Coder owns `app/index.html`:** Build the semantic page structure, reference `styles.css` and `project-data.json`, and render project cards with each project's name, owner, status, recent activity, priority, and summary.
- **Dependencies:** The data contract and shared card/CSS hooks from phase 1 are prerequisites. The stylesheet and JSON data can be developed in parallel once those interfaces are agreed. HTML integration depends on the agreed interfaces and must match both files.

### 3. Add preview configuration and integrate

- **Coder owns `.vscode/launch.json`:** Add **Run Project Pulse Dashboard**, configure it to serve from `${workspaceFolder}/app`, and open `index.html`. Use an available, deterministic preview command; avoid a directory-index URL.
- **Coder and Designer:** Resolve integration issues within their assigned files. The launch configuration depends on the app entry point and the chosen preview mechanism.
- **Orchestrator:** Review the integrated experience and confirm no file ownership overlaps remain.

### 4. Validate and hand off

- **Coder:** Run the focused checks below and report results and any limitations.
- **Designer:** Check visual hierarchy, responsive behavior, readability, and accessibility details.
- **Orchestrator:** Confirm requirements are met, summarize specialist contributions, and provide a final handoff.
- **Dependency:** Validate after all app files and the launch configuration are integrated.

## Parallel and sequential work

- **Can run in parallel:** Designer's stylesheet work and Coder's JSON data creation, once phase 1 has fixed the card hooks and data contract.
- **Can proceed in parallel with those:** Coder may draft the HTML shell, but final data rendering and CSS integration must honor the agreed interfaces.
- **Must be sequential:** Agree on requirements/interfaces before parallel implementation; finish app files before configuring and testing the launch preview; complete integrated validation before handoff.

## Validation expectations

1. Confirm all four requested files exist: `app/index.html`, `app/styles.css`, `app/project-data.json`, and `.vscode/launch.json`.
2. Parse `app/project-data.json` as JSON; verify it has a top-level `projects` array and each project includes `name`, `owner`, `status`, `recentActivity`, and `priority`.
3. Check that `app/index.html` identifies Project Pulse, loads the stylesheet and project data, and presents the required project details in cards.
4. Check that styling includes `.dashboard` and `.project-card`, clear status/priority treatments, readable spacing, and responsive behavior.
5. Verify the launch configuration is named **Run Project Pulse Dashboard**, serves from `app/`, and opens `index.html` rather than a directory listing.
6. Run the launch configuration and inspect the rendered page for missing data, broken assets, layout problems at narrow widths, and keyboard/readability issues.

## Edge cases and risks

- Handle empty or missing project data gracefully rather than displaying a broken card layout.
- Keep status and priority understandable without color alone; ensure long names, activity text, and summaries wrap without breaking the layout.
- Use consistent labels for statuses and priorities, and avoid inventing project facts beyond representative sample data.
- Ensure relative asset/data paths work from the configured `app/` serving directory.
- Confirm the selected preview command is available in the Codespace; if not, report the limitation or select an already available lightweight option rather than silently adding tooling.

## Open questions

- Which preview server or browser-debug configuration is available in the learner's Codespace? Confirm before choosing the launch command.
- Are there real project records to use, or should the dashboard ship with clearly representative sample data?
