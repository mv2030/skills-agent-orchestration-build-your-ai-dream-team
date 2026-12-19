# Project Pulse implementation plan

## Summary

Build a lightweight static dashboard for Mona's team that presents a clear list of projects, their owners, status, recent activity, priority, and contributor-friendly summaries. The app will use plain HTML, CSS, and JSON with no framework or build-time dependency. The Orchestrator will preserve non-overlapping file ownership, use the Designer for experience decisions and the Coder for implementation, then validate the integrated result.

The implementation creates:

- `app/index.html` — dashboard structure, data loading/rendering, and accessible markup
- `app/styles.css` — polished visual system, status and priority treatment, and responsive layout
- `app/project-data.json` — the dashboard's static project records
- `.vscode/launch.json` — the `Run Project Pulse Dashboard` local preview configuration

## Agent responsibilities

### Designer

The Designer owns visual and usability decisions, but may modify only `app/styles.css` and may provide markup guidance for `app/index.html`. The Designer will:

- Define the dashboard's information hierarchy and first-view clarity.
- Specify card, status, priority, spacing, typography, border, and shadow treatments.
- Use deterministic hooks such as `.dashboard` and `.project-card`.
- Design a readable, responsive layout for narrow and wide viewports.
- Define accessible contrast, focus states, semantic structure, and reduced-motion behavior where relevant.
- Avoid decorative changes that reduce clarity or require unsupported assets.

### Coder

The Coder owns implementation and may create or modify `app/index.html`, `app/project-data.json`, and `.vscode/launch.json`. The Coder may apply explicitly coordinated markup classes and hooks needed for the Designer's CSS, but should not redesign or replace the assigned visual treatment. The Coder will:

- Create the exact page title `Project Pulse`.
- Connect `styles.css` and `project-data.json`.
- Render visible project cards with the `project-card` class.
- Show each project's status, recent activity, and priority.
- Implement explicit, informative JSON and runtime error handling when data cannot be loaded.
- Create strict JSON for `.vscode/launch.json`, with no comments.
- Configure the preview to run `python3 -m http.server 5500`, use `cwd` `${workspaceFolder}/app`, and open `http://localhost:%s/index.html` through `serverReadyAction`.

### Orchestrator

The Orchestrator coordinates phases and file assignments, prevents overlapping edits, and reviews the final result. The Orchestrator does not replace the specialist responsibilities or create implementation files.

## Ordered implementation phases

### Phase 1: Establish the data and UI contract

The Coder creates `app/project-data.json` with a top-level `projects` array. Each project is an object containing:

- `name`
- `owner`
- `status`
- `recentActivity`
- `priority`

The Coder and Designer agree on a small set of status and priority values and on the project-card field labels before markup and CSS are finalized. Initial data should include multiple projects so the dashboard can be validated as a repeated card layout.

**Primary file:** `app/project-data.json`

**Exit check:** The file parses as strict JSON and every project has all five required fields.

### Phase 2: Establish markup and design direction

The Coder creates `app/index.html` after the project data contract is established, including:

- The exact title `Project Pulse`.
- A semantic page structure with a dashboard region and visible heading.
- A project-card container.
- Links/references to `styles.css` and `project-data.json`.
- Deterministic project rendering using the `project-card` class.
- Visible labels or affordances for `status`, `recentActivity`, and `priority`.
- The project's `name` and `owner`.
- Basic fallback behavior if JavaScript fetch/loading fails.

The Designer may then translate the markup contract into `app/styles.css` using `.dashboard`, `.project-card`, `border-radius`, `box-shadow`, clear contrast, consistent spacing, and responsive grid behavior.

**Primary files:** `app/index.html` and `app/styles.css`

**Exit check:** The structure exposes all required content and includes hooks that support the approved visual treatment.

### Phase 3: Add the VS Code launch configuration

After the app entry point exists, the Coder creates `.vscode/launch.json` with the exact configuration name `Run Project Pulse Dashboard`. It must serve from the `app/` directory, use `python3 -m http.server 5500`, and open `http://localhost:%s/index.html` rather than the server directory listing.

**Primary file:** `.vscode/launch.json`

**Exit check:** The launch file is strict JSON and resolves the working directory to `${workspaceFolder}/app` for a browser request to `index.html`.

### Phase 4: Integrate and validate

The Orchestrator confirms that the data, markup, styling, and launch target agree and that no specialist changed an out-of-scope file. The Coder performs syntax and runtime checks; the Designer verifies visual and accessibility outcomes; the Orchestrator reviews the integrated result.

**Exit check:** The dashboard can be reached from the launch configuration and all required content and selectors are visible.

## File assignments

| File | Owner | Responsibility |
| --- | --- | --- |
| `app/project-data.json` | Coder | Define the top-level `projects` array and all required project fields. |
| `app/index.html` | Coder | Create the exact Project Pulse title, semantic structure, stylesheet/data references, and project-card rendering. |
| `app/styles.css` | Designer | Create `.dashboard`, `.project-card`, badge and priority styling, visual polish, and responsive behavior. |
| `.vscode/launch.json` | Coder | Create the strict JSON launch configuration for the app preview. |

## Dependencies

- `app/index.html` depends on the data contract in `app/project-data.json` so rendering names, fields, and labels consistently.
- `app/styles.css` depends on the HTML hooks and card structure in `app/index.html`, especially `.dashboard` and `.project-card`.
- `app/project-data.json` should be valid before index rendering is fully validated.
- `.vscode/launch.json` depends on `app/index.html` existing at the app root and on port 5500 being available.
- Integration validation depends on all four files being present.
- No implementation dependency requires a framework, package manager, external API, or build step.

## Parallel and sequential work decisions

### Parallel work

- The Designer may prepare visual direction and CSS once the agreed markup/data hooks are known.
- The Coder may create `app/project-data.json` and `.vscode/launch.json` while CSS work proceeds, as each has independent file scope.
- Data validation and launch-configuration authoring may occur in parallel after the contract and app entry point are established.

### Sequential work

- The data contract must precede final dynamic rendering in `app/index.html`.
- The HTML structure and deterministic hooks must precede final CSS completion to avoid mismatched selectors.
- `app/index.html` must exist before launch behavior can be meaningfully validated.
- Final integration validation must follow creation of all four files.
- Any required correction should be assigned back to the responsible owner rather than having the Orchestrator edit the specialist files.

## Edge cases and risks

- Avoid a blank page if JSON loading fails; render a clear error state or fallback message.
- Handle missing or empty `projects` data without leaking JavaScript exceptions into the page.
- Keep card text readable if project names or activity strings are long.
- Use sufficient contrast for status and priority badges.
- Preserve keyboard and screen-reader usability; cards should use semantic headings and no inaccessible interactive-only presentation.
- Use a responsive grid that collapses cleanly on small screens.
- Avoid assuming network access or third-party assets; the static app should work locally.
- Ensure launch configuration JSON has no comments or trailing commas.
- Stop a preview server after validation and report the port 5500 as a local preview dependency.

## Validation expectations

### File and syntax validation

- `app/project-data.json` passes `python3 -m json.tool app/project-data.json`.
- `.vscode/launch.json` passes `python3 -m json.tool .vscode/launch.json`.
- The HTML references `styles.css` and `project-data.json`.
- The HTML contains the exact title `Project Pulse`.
- The HTML contains project-card markup and renders `status`, `recentActivity`, and `priority`.
- The stylesheet contains `.dashboard`, `.project-card`, `border-radius`, and `box-shadow`.
- Launch JSON contains `Run Project Pulse Dashboard`, `python3 -m http.server 5500`, `cwd` set to `${workspaceFolder}/app`, `serverReadyAction`, and `http://localhost:%s/index.html`.

### Data validation

- `app/project-data.json` has a top-level `projects` key.
- Every project contains `name`, `owner`, `status`, `recentActivity`, and `priority`.
- Values are JSON strings or otherwise consistent with the rendering contract.
- At least one project has no special data or owner assumptions that could prevent rendering.

### Integration and accessibility validation

- Start the VS Code `Run Project Pulse Dashboard` configuration.
- Confirm the browser opens `http://localhost:5500/index.html`, not a directory listing.
- Confirm multiple visible project cards show name, owner, status, recent activity, and priority.
- Confirm the layout remains readable at desktop and mobile widths.
- Confirm status and priority treatments remain understandable without relying only on color.
- Confirm headings and card structure provide a usable screen-reader reading order.
- Confirm keyboard focus, if controls are added, is visible and logical.

### Completion report

The Coder reports files changed and syntax/runtime validation. The Designer reports visual, responsive, and accessibility decisions. The Orchestrator confirms file ownership, integration results, launch behavior, and any remaining risk or limitation.

## Open questions

- The brief does not require a specific project count or sample project names, so the Coder should use a small representative set, preferably 3–5 projects.
- Status and priority labels are not prescribed. The Coder should use clear deterministic values and the Designer should style them consistently.
- Contributor summaries are in the story-level goal but are not a required JSON field; the Coder may include concise summaries only if they derive clearly from the existing fields and do not conflict with the required data contract.
