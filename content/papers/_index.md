---
title: Papers
date: 2026-12-14
type: landing
design:
  spacing: "6rem"
sections:
  - block: collection
    content:
      title: Featured Papers
      filters:
        folders:
          - publications
        featured_only: true
    design:
      view: article-grid
      columns: 2
  - block: collection
    content:
      title: Publications
      text: ""
      filters:
        folders:
          - publications
        exclude_featured: false
      sort_by: Date
    design:
      view: citation
---
