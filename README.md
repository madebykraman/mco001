# Ondaro — standalone static site

A static reproduction of the contributed Ondaro Framer template, based on the supplied homepage archive and the published site's sitemap and runtime.

## Run locally

```sh
npm start
```

Open http://localhost:3000. No package installation or build step is required.

## Structure

- 31 published routes, including all portfolio, service, journal, careers, and legal pages.
- Original Framer-produced HTML, style rules, breakpoints, fonts, images and client-side animation/runtime modules.
- Vercel configuration for the extensionless page URLs.
- Downloaded runtime modules and media are served locally.

## Publishing notes

This is a compiled Framer export, not the editable Framer project. The original template's social links, email addresses, canonical URL and Framer-backed form configuration are preserved. Configure your own canonical domain and form destinations before using this as a production site. Form submissions have not been tested or sent. Original Framer visitor analytics have been removed.

