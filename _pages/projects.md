---
layout: page
title: Projects
permalink: /projects/
description: Mechanical design, robotics, simulation, and hands-on engineering.
nav: true
nav_order: 2
---

<link rel="stylesheet" href="{{ '/assets/css/portfolio.css' | relative_url }}">

<div class="portfolio-grid">
{% assign selected = site.projects | sort: "importance" %}
{% for project in selected %}
<a class="portfolio-card" href="{{ project.url | relative_url }}">
{% if project.img %}
  <img class="portfolio-image" src="{{ project.img | relative_url }}" alt="{{ project.title | escape }}" loading="lazy">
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
