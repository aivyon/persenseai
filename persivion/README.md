# PERSIVION project website

An original, dependency-free static website introducing **PERSIVION**, a project by **PerSense AI**.

**Positioning:** Video & AI Pipeline Monitoring and Diagnostics.  
**Product stage:** In development.  
**Content prepared:** 2026-11-30. This is a preparation date, not a claim of public launch or first commercial use.

## Contents

- `index.html`: public introduction, conceptual monitoring illustrations, project information, and project/parent contact links.
- `styles.css`: responsive styling, focus states, and reduced-motion support.
- `app.js`: accessible illustration tabs and mobile navigation; no network calls or persistence.
- `privacy.html`: factual description of this static site's behavior and external links.
- `assets/favicon.svg`: original geometric eye illustration created for this page. It is not represented as an approved or registered brand logo.
- `sitemap.xml`: URLs for this project's introduction and privacy page.

The illustrations are clearly labeled synthetic concepts. They are not live telemetry, evidence of implemented functionality, or performance claims. Private algorithm source, customer material, employer information, and benchmark claims are not included.

## Deployment

This directory is designed to be served at **https://persenseai.com/persivion/** by the existing GitHub Pages publication of `aivyon/persenseai`. It requires no package installation, application build system, backend, paid hosting, or external font service.

The parent repository publishes `main` from its root. These files contain no Jekyll front matter and need no change to the parent's build or domain settings. Relative asset and internal links support the `persivion/` subpath. Verify both the homepage and `privacy.html` over HTTPS after every publication.

The canonical URLs, sitemap, and social URL metadata target the existing parent domain's `persivion/` path. A later domain migration requires verified ownership, routing and HTTPS, followed by matching updates to these URLs. Do not change the parent `CNAME` for this subdirectory.

## Factual publication record

After a successful deployment and a live check, save:

1. The actual public URL.
2. The full published commit SHA and its commit URL.
3. The deployment or Pages build URL and the service-recorded timestamp.
4. The actual date/time of the successful live check, including timezone.
5. A screenshot and copy of the published files.

Do not backdate commits or public-launch statements. A Git author date alone does not prove when the page became publicly available. A public site and its history document a presence; they do not constitute a trademark registration or establish a guaranteed legal priority.

## Behavior and privacy

The website code makes no API calls, sets no cookies, and uses no browser storage. It contains no analytics, trackers, accounts, forms, or third-party JavaScript. Hosting providers may process request information. External links lead to LinkedIn, PerSense AI, and GitHub's privacy policy; the contact link opens an email application.

## Links used

- Project: <https://www.linkedin.com/showcase/persivion/>
- Parent project: <https://persenseai.com>
- Email displayed on the existing parent website: `hello@persenseai.com`

These links are taken from the existing project record and parent public site. Email delivery has not been tested.

## Accessibility and verification

The page includes semantic landmarks, a skip link, visible keyboard focus, tab/arrow-key navigation for the concept panels, mobile navigation with expanded state and Escape handling, and reduced-motion support. Responsive layouts are defined for narrow mobile, tablet, and desktop screens. Final visual/browser verification and production link verification should be completed by the publishing workflow.
