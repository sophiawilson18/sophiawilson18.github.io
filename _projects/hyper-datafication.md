---
title: "Hyper-datafication and Egocentric Data Collection"
description: "A curated tracker of how AI development is reshaping data production."
tags: ["FAccT 2026", "Ongoing"]
order: 1
image: "/images/hyper-datafication/third_person_factory.svg"
---

Part of my research looks at a trend my co-authors and I call **hyper-datafication** ([Wilson et al., FAccT 2026](https://arxiv.org/abs/2602.00056)). Frontier AI systems were first built on existing data such as web pages, books and code. But increasingly, frontier AI systems are being built on data actively created for this purpose. 

> **Hyper-datafication** is the industrialised production and accumulation of data for AI model development across three coupled processes: (i) the large-scale collection and recombination of existing data sources, (ii) the use of AI systems to generate synthetic data, and (iii) the creation of purpose-built data whose primary function is to serve as training input for AI systems rather than direct human use.


## Egocentric data

Within hyper-datafication, I am currently most interested in *egocentric data*, which is a clear example of purpose-built data (the third process in hyper-datafication). Egocentric data is video recorded from a person's own point of view while they carry out a task. The footage is of no use to the people who record it, but only exists to train robots to do the same work. Many of the stories below are about how this data is produced, and by whom.

<div class="hd-explainer">
  <figure>
    <img src="/images/hyper-datafication/third_person_factory.svg" alt="A worker doing a task while wearing a head-mounted camera" loading="lazy">
    <figcaption><span class="hd-step">1</span> A worker wears a head-mounted camera while doing an everyday task.</figcaption>
  </figure>
  <figure>
    <img src="/images/hyper-datafication/pov_factory_window.svg" alt="The task seen from the camera's point of view" loading="lazy">
    <figcaption><span class="hd-step">2</span> The camera records the task from the worker's point of view.</figcaption>
  </figure>
  <figure>
    <img src="/images/hyper-datafication/robot_factory.png" alt="A robot doing the same task" loading="lazy">
    <figcaption><span class="hd-step">3</span> The footage is used to train a robot to do the same job.</figcaption>
  </figure>
</div>

## Examples of hyper-datafication in the news

{% assign stories = site.data.hyper_datafication | sort: "date" | reverse %}

<div class="hd-list">
{% for story in stories %}
  <article class="hd-item" data-type="{{ story.type | escape }}" data-region="{{ story.region | escape }}">
    <h3 class="hd-item__title"><a href="{{ story.url }}">{{ story.title }} ({{ story.source }}{% if story.date and story.date != "" %}, {{ story.date | append: "-01" | date: "%B %Y" }}{% endif %})</a></h3>
    {% if story.summary and story.summary != "" %}
    <div class="hd-item__text">{{ story.summary | markdownify }}</div>
    {% endif %}
  </article>
{% endfor %}
</div>
