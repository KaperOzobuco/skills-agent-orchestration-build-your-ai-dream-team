# Project Pulse Dashboard Implementation Plan

## Goal

Build a static, responsive Project Pulse dashboard that lets contributors see project owners, status, recent activity, and priority. Use plain HTML, CSS, and JSON without a build step or external runtime dependencies.

## File assignments and responsibilities

| File | Owner | Responsibility |
| --- | --- | --- |
| `app/index.html` | Coder | Accessible page structure; load project data; render project cards, summary, and loading, empty, or error states. |
| `app/styles.css` | Designer | Visual direction and responsive, accessible styling for the dashboard, cards, status badges, priorities, and messages. |
| `app/project-data.json` | Coder | Strict JSON containing the project records consumed by the page. |
| `.vscode/launch.json` | Coder | Strict JSON launch configuration to serve `app/` and open the dashboard. |

The Designer owns only `app/styles.css` during implementation and review. The Coder owns the other three files and does not change design-only CSS. The Designer may review the markup but should request markup changes through the Orchestrator rather than editing `app/index.html`. The Coder runs command-line validation; the Designer does not have an execution tool. The Orchestrator coordinates handoffs and integration.

## Shared implementation contract

Agree on class names and data vocabulary before the parallel build begins.

- Set the document language, character encoding, viewport, and exact page title `Project Pulse`. Link `styles.css`.
- Use one `<h1>`, a dashboard header, and a `<main class="dashboard">` containing a project grid. Each item should contain an `<article class="project-card">` with an `<h2>` and visible text labels for owner, status, priority, and recent activity.
- Include a concise project summary if useful. Keep status and priority understandable without relying on color.
- Use a top-level `projects` array. Every record must contain `name`, `owner`, `status`, `recentActivity`, and `priority`. An optional `summary` field may provide additional context.
- Proposed status values: `On track`, `At risk`, `Blocked`, and `Completed`. Proposed priority values: `High`, `Medium`, and `Low`. Confirm or adjust these terms if Mona's team has an established vocabulary.
- Preserve the required CSS hooks `.dashboard` and `.project-card`. Derive status and priority modifier classes consistently; use a neutral fallback for unrecognized values.
- Render data as text (for example, with `textContent`), not HTML, so content is not interpreted as markup.

## Ordered work and dependencies

### 1. Designer defines the visual direction

**Owner:** Designer  
**Files:** No implementation files; provide the shared contract and a concise design direction to the Orchestrator.

Set the palette, typography, spacing, responsive breakpoints, status/priority treatments, and visible keyboard-focus style. Ensure badge text contrast is at least 4.5:1 and meaning remains clear without color.

**Dependency:** This decision precedes the parallel build because both implementers rely on the same markup hooks and value vocabulary.

### 2. Build in parallel after the contract is agreed

**Designer — `app/styles.css`:**

- Style `.dashboard`, `.project-card`, the header, summary, grid, badges, priority indicators, and status/error messages.
- Make the card grid responsive, with a single column on narrow screens.
- Give project cards rounded corners and shadows; use readable typography, spacing, and contrast.
- Include visible `:focus-visible` styles, respect `prefers-reduced-motion` for transitions, and allow long content to wrap without horizontal overflow.
- Use system fonts and avoid external assets or requests.

**Coder — `app/project-data.json`, `app/index.html`, `.vscode/launch.json`:**

1. Create strict JSON with a non-empty `projects` array and 4–6 realistic placeholder records. Cover each proposed status and priority value. Keep all five required fields non-empty strings.
2. Build the page and its inline rendering script. Load `project-data.json` with `fetch()` using a relative URL, check the response and data shape, and render summary counts and cards. Show clear loading, empty, and error states. If opened through `file://`, explain that the dashboard must be served over HTTP.
3. Configure the launch entry with `"version": "0.2.0"`, name `Run Project Pulse Dashboard`, type `node-terminal`, request `launch`, command `python3 -m http.server 5500`, and `cwd` `${workspaceFolder}/app`. Use a `serverReadyAction` that detects the server port and opens `http://localhost:%s/index.html`. Do not modify `.vscode/tasks.json`.

**Dependency within Coder's work:** Create and confirm the JSON data shape before completing the page's rendering logic. The launch configuration can be authored independently, but it can only be smoke-tested once the app files exist.

### 3. Integrate and review

After both build tracks finish, the Designer reviews the page structure and visual treatment: heading hierarchy, visible labels, contrast, keyboard focus, and responsive behavior. The Designer makes any CSS-only fixes; the Coder makes any markup or script fixes. Run changes touching both HTML and CSS in ordered handoffs, not concurrently.

### 4. Validate and report

The Coder runs automated and server checks. The Orchestrator coordinates a manual launch and gathers the Designer's accessibility/design sign-off. Fix failures with the owner of the affected file, then rerun the relevant checks.

## Parallel work decisions

- **Can run in parallel:** Once the shared contract is agreed, the Designer can implement `app/styles.css` while the Coder implements the JSON, HTML, and launch configuration. These file assignments do not overlap.
- **Must run in order:** Agree on the shared contract before either track starts. Within the Coder's track, settle the data shape before finalizing the renderer. Finish both implementation tracks before integration review and validation.
- **Can run in parallel during fixes:** A CSS-only fix and an HTML-only fix can proceed in parallel. Any change that alters shared class names or markup/CSS contracts must be coordinated sequentially.
- **Do not parallelize:** Two agents editing the same file, or any HTML/CSS contract change without handoff.

## Edge cases and expected behavior

- Failed data request or `file://` usage: show a visible error that recommends the `Run Project Pulse Dashboard` launch.
- Invalid JSON or missing/non-array `projects`: show a clear error rather than a blank dashboard.
- Empty project list: show a friendly empty state.
- Missing project fields: use a clear fallback such as `Not provided` and keep other cards visible.
- Unknown status or priority: display its text using a neutral fallback style.
- Long names or activity text: wrap within the card without horizontal page overflow.
- Text containing HTML characters: display as text, never execute or render it as HTML.
- Narrow viewport: keep the dashboard readable and usable without horizontal scrolling.
- Port 5500 already in use: report that the preview server could not start; stop the existing preview or free the port rather than silently changing the required port.

## Validation expectations

### Automated checks

Run from the repository root:

1. `python3 -m json.tool app/project-data.json` and `python3 -m json.tool .vscode/launch.json` both exit successfully.
2. Verify the data has a non-empty `projects` list and each project includes non-empty string values for `name`, `owner`, `status`, `recentActivity`, and `priority`.
3. Check required workflow phrases (case-insensitive):
   - `app/index.html`: `Project Pulse`, `styles.css`, `project-data.json`, `project-card`, `status`, `recentActivity`, `priority`.
   - `app/styles.css`: `.dashboard`, `.project-card`, `border-radius`, `box-shadow`.
   - `app/project-data.json`: `projects`, `name`, `owner`, `status`, `recentActivity`, `priority`.
   - `.vscode/launch.json`: `Run Project Pulse Dashboard`, `index.html`, `${workspaceFolder}/app`, `python3 -m http.server 5500`, `http://localhost:%s/index.html`.
4. Start `python3 -m http.server 5500` from `app/`; confirm the HTML and JSON load and that `styles.css` returns HTTP 200. Stop the server after the smoke test.
5. Do not use `scripts/validate-exercise.sh` as the dashboard pass/fail check; it validates the exercise template and may fail when learner app files are present.

### Manual checks

1. In VS Code, run **Run Project Pulse Dashboard** and verify the browser opens `index.html`, not a directory listing.
2. Confirm the first view clearly presents the dashboard, summary, project cards, owners, statuses, priorities, and recent activity.
3. Inspect responsive layout around 360px, 768px, and 1280px widths. Verify keyboard focus is visible, heading order is sensible, and status/priority meaning is clear without color.
4. Exercise loading failure and empty-data states; confirm each gives useful feedback.
5. Stop the preview server after review.

## Assumptions and open decisions

- Project names, owners, and activity text are placeholders unless Mona provides real project data.
- Confirm the proposed status and priority vocabulary with Mona's team.
- Decide whether to include the optional `summary` field and whether completed projects should appear in the dashboard and active-project counts.
- Confirm the Codespace supports the proposed `node-terminal` launch configuration and `python3`. If the launch does not open the page as expected, investigate the available VS Code debugger support before changing the required command or port.

## Definition of done

- All four assigned files are present and conform to the shared contract.
- Automated JSON, content, and HTTP smoke checks pass.
- The launch opens the dashboard rather than a directory listing.
- The Designer signs off on visual quality, responsiveness, and accessibility expectations.
- The Coder reports the files changed, validation results, and any remaining risks. Agents do not stage, commit, or push.
