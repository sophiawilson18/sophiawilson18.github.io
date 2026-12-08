---
layout: archive
title: "Teaching & Supervision"
permalink: /teaching/
author_profile: true
---

{% assign sections = "teaching:Teaching,supervision:Supervision" | split: "," %}
{% for s in sections %}
{% assign parts = s | split: ":" %}
{% assign key = parts[0] %}
<h2>{{ parts[1] }}</h2>
<div class="timeline timeline--plain">
  {% for item in site.data.teaching[key] %}
  <p><strong>{{ item.year }}</strong> {% if item.url %}<a href="{{ item.url }}">{{ item.title }}</a>{% else %}<strong>{{ item.title }}</strong>{% endif %}. {{ item.role }}, {{ item.details }}.</p>
  {% endfor %}
</div>
{% endfor %}
