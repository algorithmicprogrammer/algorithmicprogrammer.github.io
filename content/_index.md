---
title: ""
summary: ""
date: "2022-10-24"
type: "landing"
design:
  spacing: "6rem"
sections:
  - block: "resume-biography-3"
    content:
      username: "me"
      text: ""
      headings:
        about: "About Me"
        education: ""
        interests: "Research Interests"
    design:
      background:
        gradient_mesh:
          enable: true
      name:
        size: "md"
      avatar:
        size: "medium"
        shape: "circle"
    ce: "section-6af4c952"
    As: "section-fd4f69e7"
  - block: "markdown"
    content:
      title: "News"
      subtitle: ""
      text: |-
        <div class="news-list">
          <div class="news-item">
            <time>Dec 2026</time>
            <p>I presented my LLM reliability research at the Illinois Institute of Technology Graduate Student Seminar.</p>
          </div>
          <div class="news-item">
            <time>Nov 2026</time>
            <p>My paper, "Configuration in Finite-Sample Redistricting Ensemble Inference: A Texas Case Study", was published in the ACM Digital Library.</p>
          </div>
          <div class="news-item">
            <time>Oct 2026</time>
            <p>I was notified that I was selected to recieve a $1,000 NSF travel grant to attend the ACM SIGSPATIAL Conference.</p>
          </div>
          <div class="news-item">
            <time>Jun 2026</time>
            <p>I presented my computational redistricting research at the Mobilization: An International Quarterly Meeting.</p>
          </div>
          <div class="news-item">
            <time>Jun 2026</time>
            <p>I was featured in the Illinois Tech College of Computing Magazine.</p>
          </div>
          <div class="news-item">
            <time>Apr 2026</time>
            <p>I presented my computational redistricting research at the Western Political Science Association Annual Meeting.</p>
          </div>
          <div class="news-item">
            <time>Mar 2026</time>
            <p>I presented my computational redistricting research at the American Association of Geographers Annual Meeting.</p>
          </div>
          <div class="news-item">
            <time>Feb 2026</time>
            <p>My story was featured on the Illinois Tech website.</p>
          </div>
        </div>
    design:
      columns: "1"
    ce: "section-ce0a5da3"
    As: "section-16258fc7"
  - block: "collection"
    content:
      title: "Featured Papers"
      filters:
        folders:
          - "publications"
        featured_only: true
    design:
      view: "article-grid"
      columns: 2
    ce: "section-papers"
    id: "papers"
    As: "section-cf4480d1"
  - block: "collection"
    content:
      title: "Publications"
      text: ""
      filters:
        folders:
          - "publications"
        exclude_featured: false
      sort_by: "Date"
    design:
      view: "citation"
    ce: "section-3932879e"
    As: "section-285a0833"
  - block: "collection"
    content:
      title: "Presentations"
      filters:
        folders:
          - "events"
    design:
      view: "card"
    ce: "section-talks"
    id: "talks"
    As: "section-7cacf288"
  - block: "collection"
    content:
      title: "Recent News"
      subtitle: ""
      text: ""
      page_type: "blog"
      count: 10
      filters:
        author: ""
        category: ""
        tag: ""
        exclude_featured: false
        exclude_future: false
        exclude_past: false
        publication_type: ""
      offset: 0
      order: "desc"
    design:
      view: "card"
      spacing:
        padding:
          - 0
          - 0
          - 0
          - 0
    ce: "section-news"
    id: "news"
    As: "section-00d195e3"
---
