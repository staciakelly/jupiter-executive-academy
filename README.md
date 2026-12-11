# Jupiter Executive Academy

A browser based personal executive education academy. The site is a single static HTML application with no build step, third party libraries, analytics, or backend.

## What it includes

- Executive learning dashboard and a structured study schedule
- Ten corporate strategy modules plus the Executive Readiness Capstone
- Original self-contained class notes, application steps, and work products so the course can be completed when books are unavailable
- Practical framework cards that explain what each framework does, how to apply it, and common limitations
- Curated live article links for every module, with short explanations of how each article relates to the class work
- Interactive assessments with scoring and feedback, with each question tagged to the framework it tests
- Executive exercises and simulations using fictional government contracting and enterprise examples
- Personal notes, searchable strategy glossary, and War Room relationship register
- Learning record export and import, plus exercise copying for Jupiter coaching
- Responsive layouts for desktop, tablet, and mobile browsers
- Progress saved in the current browser's local storage

## Privacy and security

This repository and GitHub Pages site are public. Do not put confidential employer information, real pipeline details, credentials, or other sensitive material in the academy. Use fictional or sanitized scenarios. Study records stay in the browser profile's local storage unless you choose to export a backup. They do not synchronize between devices. Anyone with access to the same browser profile can access its local study records. The site does not send them to a server.

## Run locally

Open `index.html` in a current browser. No installation or build command is required. Some browsers restrict local storage for files opened directly from disk; the hosted HTTPS site provides the intended persistent storage context.

## Maintenance

1. Edit `index.html` in the repository root.
2. Keep the application self contained; avoid paid services, external dependencies, and backend storage unless the privacy model is intentionally redesigned.
3. Keep examples fictional and remove personal or employer identifiers from public content.
4. To add a learning module or future learning track, extend the `modules` data near the start of the script. Each module includes its schedule day, estimated time, self-contained class notes, framework explanations, application example, exercise, optional reading references, related online articles, and assessment questions. Keep `frameworkCards` and `assessmentFrameworks` aligned with module order so every quiz question names the concept it tests. Progress uses the module count dynamically.
5. Commit changes to the `main` branch. GitHub Pages publishes the root directory from `main`.

## GitHub Pages

In the repository, open **Settings → Pages**, set **Deploy from a branch**, choose **main** and **/(root)**, then save. HTTPS is enabled by GitHub Pages. GitHub may need a few minutes to publish after the first setup or a later commit.
