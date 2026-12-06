# AI workflow and agentic review

## Context given to the agent
I gave Claude the project template (all docs and `AGENTS.md`) and the file `src/index.html` and asked it to review the code for bugs, accessibility, security and quality. The acceptance criteria from `AGENTS.md` (three languages, mobile layout, navigation, HTTPS, no secrets) were the reference.

## Review findings

| ID | Suggestion | Decision | Reason | Evidence (commit, file, test) |
| --- | --- | --- | --- | --- |
| R-01 | In dark mode the active language button has white text on a light blue background (low contrast). Use a dark text colour there. | Accepted | Real readability and accessibility problem (NFR-03). | `src/index.html`, CSS rule `.lang button[aria-pressed="true"]`; test T-08 |
| R-02 | Add `<link rel="icon" href="data:,">` so the browser does not request a missing favicon. | Accepted | Removes a 404 error from the console; one line, no risk. | `src/index.html` head |
| R-03 | Check that every skill and claim on the site is true (HTML, CSS, JavaScript, Git). | Accepted | The privacy document lists false claims as a risk. | `src/index.html` skills list; `docs/02_content_privacy.md` |
| R-04 | Add a link to the GitHub repository in the "This website" project card. | Rejected | Optional and the links already appear in README and the submission files; I kept the page simple because of limited time. | `README.md` |
| R-05 | Split CSS and JavaScript into separate files. | Rejected | Better structure, but a single file is easier to host and review for this small site; listed as a next improvement. | `docs/03_design.md`, `docs/07_reflection.md` |
| R-06 | Have the Kazakh and Russian text checked by a native speaker. | Rejected for now | No reviewer was available before the deadline; recorded as a limitation. | `docs/07_reflection.md` |
