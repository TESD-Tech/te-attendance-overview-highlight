# Copilot Instructions for TE Tech Attendance Overview

This is a PowerSchool SIS plugin project that provides UI customizations for the student attendance overview page.

## Build and Tooling
- **Build Plugin:** Run `npx ps-package` or `./node_modules/.bin/ps-package`. This will increment the version, copy files to `dist/`, and generate installable zip archives in the `plugin_archive/` directory.
- **Package Manager:** The project uses `pnpm`. Run `pnpm install` to manage dependencies.
- **Tests/Linting:** There is no testing or linting suite configured for this project.

## High-Level Architecture
- **Plugin Structure:** The project is a client-side PowerSchool customization. Source files in `src/powerschool/WEB_ROOT/` directly mirror the PowerSchool server directory structure.
- **Wildcards & Fragments:** Customizations are injected into PowerSchool UI via page fragments (e.g., `.content.footer.txt` and `wildcards/*.txt` files).
- **DOM Manipulation:** The logic is written in vanilla JavaScript, heavily utilizing `MutationObserver` and direct DOM queries (e.g., `#content-main`) to hook into existing PowerSchool SIS UI structures.
- **State Management:** User settings (like color preferences and enabled highlights) are stored and loaded from client-side cookies.

## Key Conventions
- **Vanilla Web Technologies:** Write strictly vanilla JavaScript (ES6 classes like `AttendanceHighlighter`), raw CSS, and HTML. Do not assume or introduce build tools, transpilers, or frontend frameworks.
- **File Wrappers:** Ensure the contents of injected `.txt` files are wrapped in identifying HTML comments (e.g., `<!-- START filename.txt -->` and `<!-- END filename.txt -->`) for easier debugging inside PowerSchool.
- **PowerSchool Tags:** The system relies on parsing PowerSchool-specific data tags rendered into HTML element attributes (e.g., matching selectors like `th[title^="~(f.currentdate)"]`). Do not alter these selector expectations without checking PowerSchool rendering behavior.
