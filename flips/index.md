---
layout: default
title: FLIPs
nav_order: 6
description: Freeside Linux Improvement Proposals (design proposals and RFCs).
---

# FLIPs (Freeside Linux Improvement Proposals)

FLIPs are formal design documents proposing new features, architectural changes, or standards for Freeside OS. Each proposal's status badge is rendered automatically from its YAML front matter.

## Proposals

<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Proposal</th>
      <th>Status</th>
      <th>Component</th>
      <th>Created</th>
    </tr>
  </thead>
  <tbody>
    {% assign flip_pages = site.pages | where_exp: "p", "p.flip" | sort: "flip" | reverse %}
    {% for p in flip_pages %}
      {% assign flip_str = p.flip | append: "" | prepend: "0000" | slice: -4, 4 %}
      {% if flip_str != "0000" %}
        {% assign st = p.status | default: "draft" | downcase | strip %}
        {% assign flip_prefix = "FLIP-" | append: flip_str | append: ": " %}
        <tr>
          <td><code>FLIP-{{ flip_str }}</code></td>
          <td><a href="{{ p.url | relative_url }}">{{ p.title | remove_first: flip_prefix }}</a></td>
          <td><span class="flip-status flip-status-{{ st }}">{{ st | upcase }}</span></td>
          <td><code>{{ p.component | default: "-" }}</code></td>
          <td>{{ p.created | default: "-" }}</td>
        </tr>
      {% endif %}
    {% endfor %}
  </tbody>
</table>

## Proposing a FLIP

1. Copy [FLIP-0000: Template](FLIP-0000-template.md) to a new numbered file (`FLIP-XXXX-short-title.md`).
2. Fill in the YAML front matter (`flip`, `title`, `authors`, `status`, `created`, `type`, `component`) and keep `layout: flip`, `parent: FLIPs`, and `nav_order`.
3. Open a pull request against `freeside-os/docs` for review.
