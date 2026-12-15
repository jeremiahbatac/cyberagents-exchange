---
name: "Tenable Customer Doc"
author: "jeremiahbatac"
github_url: "https://github.com/jeremiahbatac/tenable-customer-doc"
description: "Builds Tenable-branded Word documents for customers: click-by-click technical guides, in-text clickable citations on every claim, and no stale dates."
license: "MIT"
tier: "contributed"
tags: ["documentation", "how-to-guides", "citations", "word", "docx", "customer-facing"]
domains: ["platform-operations"]
integrations: ["Tenable"]
date_added: 2026-12-15
contribution_agreement_date: 2026-12-15T08:19:00Z
works_with_tenable_hexa_mcp: false
compatible_platforms: ["Claude Desktop", "Claude Cowork"]
invocation: "Name the skill in your request, for example: Use tenable-customer-doc to build a step-by-step guide for installing a Nessus Agent on Windows."
---

A Claude skill that turns research into a polished, Tenable-branded Word document you can hand to a customer or prospect. It is built for two jobs: customer-facing briefs and integration guides, and step-by-step technical how-to guides for readers who know nothing.

## What it does

- Applies a Tenable-style layout: dark title block with logo, lime accents, light-gray callout boxes, dark-header tables, and a branded footer with page numbers.
- Puts a clickable in-text citation at every factual claim, and lists every source in a References section. Only sources that were actually opened are cited.
- Writes procedures as exhaustive click-by-click steps: one action per step, exact on-screen labels in bold, and an expected result after tricky steps.
- Keeps documents reusable: no creation date, no customer name, no "Prepared for" line, no em or en dashes.

## How it works

Claude reads SKILL.md, researches the topic with its normal web search and fetch tools, then assembles the document with a small docx-js component library (`scripts/docx_helpers.js`) and a template script (`scripts/build_template.js`). It converts the result to PDF to check the pages visually, scans for dashes, and delivers the `.docx`. The skill's scripts make no network calls. It requires Node.js and the `docx` npm package. The bundled images are Tenable brand assets used for the logo, footer and legend.
