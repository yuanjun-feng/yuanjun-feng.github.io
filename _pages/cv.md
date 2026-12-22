---
layout: folio-page
permalink: /cv/
last_modified_at: 2026-12-22
title: Curriculum Vitae
eyebrow: Background & experience
description: Yuanjun Feng’s research, funding, teaching, and professional experience.
nav: true
nav_order: 5
---

<div class="cv-actions"><a class="button-link" href="{{ '/assets/pdf/cv.pdf' | relative_url }}">Open CV <span class="file-type">PDF</span> ↗</a><a class="text-link" href="{{ '/assets/pdf/cv.pdf' | relative_url }}" download="CV-Yuanjun-Feng.pdf">Download a copy ↓</a></div>
<object class="cv-preview" data="{{ '/assets/pdf/cv.pdf' | relative_url }}" type="application/pdf" aria-label="Yuanjun Feng’s curriculum vitae"><p>Your browser does not display PDFs inline. <a href="{{ '/assets/pdf/cv.pdf' | relative_url }}">Open the CV here.</a></p></object>

<section class="section" id="funding" aria-labelledby="funding-title">
  <div class="section-top"><h2 id="funding-title">Research funding</h2></div>
  <ul class="news-list">
    {% for grant in site.data.resume.funding %}
      <li>
        <span>{{ grant.years }}</span>
        <div><strong>{{ grant.name | escape }}</strong>{% if grant.institution %}, {{ grant.institution | escape }}{% endif %} · {{ grant.amount }}</div>
      </li>
    {% endfor %}
  </ul>
</section>
