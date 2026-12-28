---
title: "Glossary"
date: 2026-12-28
description: "What the technical words and abbreviations on ScanGov sites mean."
icon: "fa-solid fa-spell-check"
category: "standards-reference"
topics:
  - ScanGov
---

ScanGov pages link a word to this page the first time they use it.

## Words

<dl>
{%- for entry in glossary | sort(false, false, 'term') %}
  <dt id="{{ entry.slug }}">{{ entry.term }}</dt>
  <dd>{{ entry.definition }}</dd>
{%- endfor %}
</dl>

## Abbreviations

<dl>
{%- for key, full in abbreviations | dictsort %}
  <dt id="abbr-{{ key | lower }}"><abbr title="{{ full }}">{{ key }}</abbr></dt>
  <dd>{{ full }}</dd>
{%- endfor %}
</dl>
