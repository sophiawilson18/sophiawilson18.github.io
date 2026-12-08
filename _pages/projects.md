---
layout: archive
title: "Projects"
permalink: /projects/
author_profile: true
---

{% include base_path %}

<div class="project-grid">
{% assign sorted_projects = site.projects | sort: "order" %}
{% for project in sorted_projects %}
<a class="project-card{% if project.image %} project-card--with-image{% endif %}" href="{{ project.url }}">
  {% if project.image %}
  <div class="project-card__media"><img src="{{ project.image }}" alt="" width="160" height="150" loading="lazy"></div>
  {% endif %}
  <div class="project-card__body">
    <div class="project-card__title">{{ project.title }}</div>
    <div class="project-card__description">{{ project.description }}</div>
    <span class="project-card__cta">Explore project &rarr;</span>
  </div>
</a>
{% endfor %}
</div>
