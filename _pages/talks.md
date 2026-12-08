---
layout: archive
title: "Talks & Panels"
permalink: /talks/
author_profile: true
---

<div class="about-layout">
<div class="about-main">
{% assign sections = "academia:Academia,industry:Industry & Professional,public:Public & Outreach,media:Media" | split: "," %}
{% for s in sections %}
{% assign parts = s | split: ":" %}
{% assign key = parts[0] %}
<h2>{{ parts[1] }}</h2>
<div class="timeline timeline--plain">
  {% for item in site.data.talks[key] %}
  <p><strong>{{ item.date }}</strong> {% if item.url %}<a href="{{ item.url }}">{{ item.title }}</a>{% else %}<strong>{{ item.title }}</strong>{% endif %}. {{ item.kind }}, {{ item.event }}.</p>
  {% endfor %}
</div>
{% endfor %}
</div>

<aside class="about-photos">
  {% for photo in site.data.talks.photos %}
  <figure>
    <a href="{{ photo.image }}" title="{{ photo.caption | strip_html | escape }}"><img src="{{ photo.image }}" alt="{{ photo.caption | strip_html | escape }}" loading="lazy"></a>
    <figcaption><span class="photo-date">{{ photo.date }}</span> {{ photo.caption }}</figcaption>
  </figure>
  {% endfor %}
</aside>
</div>
