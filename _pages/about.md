---
layout: about
title: About
permalink: /
subtitle: Mechanical Engineering · Sejong University
selected_papers: false
social: false
---

<link rel="stylesheet" href="{{ '/assets/css/portfolio.css' | relative_url }}">

<div class="portfolio-intro">
I am a mechanical engineering undergraduate at Sejong University in Seoul, South Korea, interested in robotics, mechanical design, and engineering innovation. I enjoy translating engineering ideas into CAD models, simulations, and physical prototypes.
</div>

<h2 class="portfolio-section">Selected Research &amp; Projects</h2>

<div class="portfolio-grid">
{% assign selected = site.projects | sort: "importance" %}
{% for project in selected %}
<a class="portfolio-card" href="{{ project.url | relative_url }}">
{% if project.img %}
  <div class="portfolio-image-frame{% if project.img_rotate == 90 %} portfolio-image-frame--rotated{% elsif project.img_fit == 'portrait-lower' %} portfolio-image-frame--portrait{% endif %}">
    <img class="portfolio-image" src="{{ project.img | relative_url }}" alt="{{ project.title | escape }}" loading="lazy">
  </div>
{% endif %}
  <div class="portfolio-card-body">
    <span class="portfolio-type">{{ project.track }}</span>
    <h3>{{ project.title }}</h3>
    <p>{{ project.description }}</p>
    <span class="portfolio-link">View project →</span>
  </div>
</a>
{% endfor %}
</div>

[GitHub](https://github.com/TaehunJang-lab) · [CV]({{ '/cv/' | relative_url }})
