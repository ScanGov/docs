---
title: "Tasklist"
date: 2026-07-17
modified: 2026-12-28
description: "How to use the ScanGov tasklist to prioritize fixes."
icon: "fa-solid fa-square-check"
category: "getting-started"
topics:
  - ScanGov
videos:
  - id: gH2d_a7n8oo
    title: Tasklist
  - id: ncIBUxnX7vc
    title: Getting issue details
---

Every site has a tasklist — a prioritized list of the [standards](/standards) it currently fails, sorted so the most frequently occurring issues surface first.

## Filtering by indicator

Use the tabs at the top of the tasklist to filter by [indicator](/indicators) ({% term "botability", "Botability" %}, Accessibility, Usability, Security, Readability), or view "All" to see everything at once.

On the Accessibility tab, select the {% abbr "WCAG" %} tab to see only the issues for your site's [WCAG target](/wcag).

## Getting issue details

Click Get issue on any task to open a pre-populated report with:

* The standard that's failing and how often it was detected
* What's expected, and why it matters
* Reference links to the standard and related guidance

Click the copy button in the report to copy all of this to your clipboard — ready to paste into a ticket for your team or vendor.

## What counts toward a task

Sitewide issues (like a missing {% term "sitemap" %} or `security.txt` file) are flagged once per domain, not once per page. Everything else is counted by how many pages it affects.

## Exporting the whole list

To work through the tasklist outside of ScanGov — in a spreadsheet, a project board, or handed to an AI coding agent — see [Download issues](/download-issues).
