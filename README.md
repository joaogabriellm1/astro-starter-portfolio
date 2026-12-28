# Astro Starter — portfolio case study

A reusable foundation for content-managed websites built with Astro. The starter brings common site needs into one consistent base, so a project can focus on its information architecture and visual identity instead of rebuilding the same plumbing.

> This public repository is a documentation-only case study. It does not include the private starter source, client content or brand assets, deployment settings, credentials, or tenant-specific configuration.

## Project goals

- Establish a predictable structure for pages, reusable components, and CMS-managed content.
- Keep editable content and the public website aligned through explicit collection schemas.
- Provide a privacy-conscious baseline for consent, contact, and messaging features.
- Support fast static site delivery with a modern edge deployment target.

## Solution overview

The starter combines Astro with Tailwind CSS and Sveltia CMS. It includes patterns for editorial content, privacy and cookie consent, WhatsApp contact, and a contact form. Each feature is intended to be removed when a site does not need it, keeping the generated project focused.

Content collections define the shape of what editors can manage. Page templates consume those collections, while shared layout and UI components keep visual rules consistent across routes. Deployment is designed for Cloudflare Workers, with environment-specific values supplied outside the source code.

## Engineering decisions

- **Content model first:** CMS schemas and page rendering are designed to stay in sync.
- **Small reusable components:** shared layout and UI patterns reduce duplication across pages.
- **Privacy-aware defaults:** consent and contact flows are explicit and configurable.
- **Performance-oriented delivery:** Astro's static output and edge hosting support efficient page delivery.
- **Replaceable examples:** starter content and assets are treated as scaffolding and should be removed before a real launch.

## Technology

Astro, Sveltia CMS, Tailwind CSS, and Cloudflare Workers.

## My role

I built and maintained this reusable starter within Criativiarte as a foundation for client website projects. This case study summarizes the system design and trade-offs; it does not expose client work or reproduce the internal source repository.

## Public-copy contents

This repository contains only this README. There are no runnable templates, client assets, environment files, credentials, live endpoints, or deployment manifests here.
