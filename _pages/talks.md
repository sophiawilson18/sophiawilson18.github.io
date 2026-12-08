---
layout: archive
title: "Talks & Panels"
permalink: /talks/
author_profile: true
---

{% assign sections = "academia:Academia,industry:Industry & Professional,public:Public & Outreach,media:Media" | split: "," %}
{% for s in sections %}
{% assign parts = s | split: ":" %}
{% assign key = parts[0] %}
{% assign photos = site.data.talks.photos[key] %}
<h2>{{ parts[1] }}</h2>
{% if photos %}
<div class="talk-photos">
  {% for photo in photos %}
  <figure>
    <a href="{{ photo.image }}" title="{{ photo.caption | strip_html | escape }}"><img src="{{ photo.image }}" alt="{{ photo.caption | strip_html | escape }}" loading="lazy"></a>
    <figcaption><span class="photo-date">{{ photo.date }}</span> {{ photo.caption }}</figcaption>
  </figure>
  {% endfor %}
</div>
{% endif %}
<ol class="teach-list">
  {% for item in site.data.talks[key] %}
  <li class="teach-item">
    <span class="teach-year">{{ item.date }}</span>
    <div class="teach-body">
      <div class="teach-title">{% if item.url %}<a href="{{ item.url }}">{{ item.title }}</a>{% else %}{{ item.title }}{% endif %}</div>
      <div class="teach-meta"><span class="teach-role">{{ item.kind }}</span> · {{ item.event }}</div>
    </div>
  </li>
  {% endfor %}
</ol>
{% endfor %}
