---
layout: archive
title: "Projects"
permalink: /projects/
author_profile: true
---

{% include base_path %}

<p class="project-intro">Ongoing projects that grow out of my research.</p>

<div class="project-grid">
{% assign sorted_projects = site.projects | sort: "order" %}
{% for project in sorted_projects %}
<a class="project-card{% if project.image %} project-card--with-image{% endif %}" href="{{ project.url }}">
  {% if project.image %}
  <div class="project-card__media"><img src="{{ project.image }}" alt="" loading="lazy"></div>
  {% endif %}
  <div class="project-card__body">
    {% if project.tags %}
    <div class="project-card__tags">
      {% for tag in project.tags %}
      <span class="project-card__tag">{{ tag }}</span>
      {% endfor %}
    </div>
    {% endif %}
    <div class="project-card__title">{{ project.title }}</div>
    <div class="project-card__description">{{ project.description }}</div>
    {% if project.tracker %}
    {% assign items = site.data[project.tracker] %}
    {% assign latest = items | sort: "date" | last %}
    <div class="project-card__stats">
      <span><strong>{{ items.size }}</strong> stories tracked</span>
      {% if latest.date and latest.date != "" %}<span>Latest: {{ latest.date | append: "-01" | date: "%b %Y" }}</span>{% endif %}
    </div>
    {% endif %}
    <span class="project-card__cta">Explore project &rarr;</span>
  </div>
</a>
{% endfor %}
</div>
