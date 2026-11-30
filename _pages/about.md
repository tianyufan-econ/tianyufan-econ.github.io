---
permalink: /
title: "Tianyu Fan"
layout: academic
redirect_from:
  - /about/
  - /about.html
---

<div class="introduction">
  <p>My research studies how technologies, geopolitics, and structural change shape economic growth, international trade, and the distribution of income.</p>
  <p>I received my Ph.D. in Economics from Yale University in 2026. My fields are macroeconomics, international trade, and labor and technology.</p>
</div>

<div id="research">
{% for section in site.data.research %}
<section class="research-section" aria-labelledby="{{ section.id }}">
  <h2 class="section-title" id="{{ section.id }}">{{ section.title }}</h2>
  {% for paper in section.papers %}
    {% include academic-paper.html paper=paper %}
  {% endfor %}
</section>
{% endfor %}
</div>

<section class="research-section data-intro" aria-labelledby="data">
  <h2 class="section-title" id="data">Data</h2>
  <h3><a href="{{ '/data/' | relative_url }}">Global Geopolitical Events Database</a></h3>
  <p>Bilateral geopolitical alignment across 193 countries, 1950–2024.</p>
  <div class="paper-resources"><a href="{{ '/data/' | relative_url }}">Data and documentation</a></div>
</section>
