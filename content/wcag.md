---
title: "WCAG"
date: 2026-12-06
modified: 2026-12-28
description: "How ScanGov checks your site against WCAG versions and levels."
icon: "fa-solid fa-universal-access"
category: "product"
topics:
  - ScanGov
---

The [Web Content Accessibility Guidelines (WCAG)](https://standards.scangov.org/wcag/) are rules for making websites work for people with disabilities. ScanGov shows which [accessibility](https://standards.scangov.org/accessibility/) issues break a WCAG rule.

## Versions and levels

Each [WCAG rule](https://standards.scangov.org/wcag/) has a level: A, AA or AAA. Level AA includes every Level A rule, so you need to fix both A and AA issues to meet AA.

Newer versions add rules. A site that meets WCAG 2.2 AA also meets 2.1 AA and 2.0 AA.

<div class="table-responsive">
  <table class="table">
    <caption class="visually-hidden">WCAG targets and who uses them</caption>
    <thead>
      <tr>
        <th scope="col">Target</th>
        <th scope="col">Who uses it</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td>WCAG 2.2 AA</td>
        <td>The current version, and the ScanGov default</td>
      </tr>
      <tr>
        <td>WCAG 2.1 AA</td>
        <td>State and local governments, under the Americans with Disabilities Act (ADA) Title II rule</td>
      </tr>
      <tr>
        <td>WCAG 2.0 AA</td>
        <td>Federal agencies, under Section 508</td>
      </tr>
    </tbody>
  </table>
</div>

## Set your target

Administrators can set a target for each site. Everyone in your organization sees the same target.

1. Open the site and select Settings.
2. Under WCAG target, choose a version and level.
3. Select Save.

Grades and scores do not change. You do not need to rescan.

## Review your issues

Open the [Accessibility](https://standards.scangov.org/accessibility/) {% term "indicator" %}. The WCAG card shows how many checks fail for your target. Select the card to see those issues. The issues list and the [tasklist](/tasklist) Accessibility tab start with every [accessibility](https://standards.scangov.org/accessibility/) issue. Select the WCAG tab to see only the issues for your target.

The WCAG column names the rule each check tests. "Not a direct WCAG match" means a failed check does not always break a [WCAG rule](https://standards.scangov.org/wcag/). These issues still count toward your accessibility score.

On [scangov.org](https://scangov.org), the WCAG card always uses WCAG 2.2 AA and covers the homepage only.

## What the count means

The count covers automated checks only. They can find many problems, but they cannot test every [WCAG rule](https://standards.scangov.org/wcag/). Zero issues does not mean your site fully meets WCAG. Test by hand too, with a keyboard and a {% term "screen-reader" %}.

A few checks are stricter than WCAG. A page can fail one and still meet the rule.
