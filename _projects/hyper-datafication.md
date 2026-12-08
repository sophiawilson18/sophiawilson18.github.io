---
title: "Hyper-Datafication"
description: "A curated tracker of how AI development is reshaping data production."
tags: ["FAccT 2026", "Ongoing"]
order: 1
---

In our paper [How Hyper-Datafication Impacts the Sustainability Costs in Frontier AI](https://arxiv.org/abs/2602.00056) (FAccT 2026), we define hyper-datafication as:

> **Hyper-datafication** is the industrialised production and accumulation of data for AI model development across three coupled processes: (i) the large-scale collection and recombination of existing data sources, (ii) the use of AI systems to generate synthetic data, and (iii) the creation of purpose-built data whose primary function is to serve as training input for AI systems rather than direct human use.

This shift - from building models *from* data to actively *creating* data *for* models - is not an abstract trend. It is happening right now, with real environmental, economic, and social costs that often go unexamined. Occasionally, some of these stories make it into the news. This page is my attempt to keep track of them as they emerge. If you come across stories, feel free to send them my way.

## Purpose-built data: the case of egocentric data

A clear example of the third process, purpose-built data, is *egocentric data*: video recorded from a person's own point of view while they do a task. The footage has no use for the people recording it; it is produced to train robots to do the same work. Many of the stories below are about how this data is being produced.

<div class="hd-explainer">
  <figure>
    <img src="/images/illustrations/third_person_factory.svg" alt="A worker doing a task while wearing a head-mounted camera" loading="lazy">
    <figcaption><span class="hd-step">1</span> A worker wears a head-mounted camera while doing an everyday task.</figcaption>
  </figure>
  <figure>
    <img src="/images/illustrations/pov_factory_window.svg" alt="The task seen from the camera's point of view" loading="lazy">
    <figcaption><span class="hd-step">2</span> The camera records the task from the worker's point of view.</figcaption>
  </figure>
  <figure>
    <img src="/images/illustrations/robot_factory.png" alt="A robot doing the same task" loading="lazy">
    <figcaption><span class="hd-step">3</span> The footage is used to train a robot to do the same job.</figcaption>
  </figure>
</div>

## In the news

{% assign stories = site.data.hyper_datafication %}
{% assign types = stories | map: "type" | uniq | sort %}
{% assign regions = stories | map: "region" | uniq | sort %}

<div class="hd-filters" aria-label="Filter stories">
  <div class="hd-filter-group" data-filter="type">
    <span class="hd-filter-label">Type</span>
    <button type="button" class="hd-chip is-active" data-value="">All</button>
    {% for t in types %}<button type="button" class="hd-chip" data-value="{{ t | escape }}">{{ t }}</button>{% endfor %}
  </div>
  <div class="hd-filter-group" data-filter="region">
    <span class="hd-filter-label">Region</span>
    <button type="button" class="hd-chip is-active" data-value="">All</button>
    {% for r in regions %}<button type="button" class="hd-chip" data-value="{{ r | escape }}">{{ r }}</button>{% endfor %}
  </div>
  <p class="hd-count"><span id="hd-count">{{ stories.size }}</span> stories</p>
</div>

<div class="hd-grid">
{% for story in stories %}
  <article class="hd-card" data-type="{{ story.type | escape }}" data-region="{{ story.region | escape }}">
    {% if story.image %}
    <a class="hd-card__media" href="{{ story.image }}" title="{{ story.title | escape }}"><img src="{{ story.image }}" alt="" loading="lazy"></a>
    {% endif %}
    <div class="hd-card__body">
      <div class="hd-card__tags"><span>{{ story.type }}</span><span>{{ story.region }}</span></div>
      <h3 class="hd-card__title">{{ story.title }}</h3>
      <a class="hd-card__source" href="{{ story.url }}">{{ story.source }}{% if story.date and story.date != "" %} · {{ story.date | append: "-01" | date: "%b %Y" }}{% endif %}</a>
      {% if story.summary and story.summary != "" %}
      <div class="hd-card__text">{{ story.summary | markdownify }}</div>
      <button type="button" class="hd-card__more" hidden>Read more</button>
      {% endif %}
    </div>
  </article>
{% endfor %}
</div>

<p class="hd-empty" hidden>No stories match these filters.</p>

<script>
(function () {
  var cards = document.querySelectorAll('.hd-card');
  var active = { type: '', region: '' };

  function applyFilters() {
    var shown = 0;
    cards.forEach(function (card) {
      var ok = (!active.type || card.dataset.type === active.type) &&
               (!active.region || card.dataset.region === active.region);
      card.hidden = !ok;
      if (ok) shown++;
    });
    document.getElementById('hd-count').textContent = shown;
    document.querySelector('.hd-empty').hidden = shown > 0;
  }

  document.querySelectorAll('.hd-filter-group').forEach(function (group) {
    group.addEventListener('click', function (e) {
      var chip = e.target.closest('.hd-chip');
      if (!chip) return;
      group.querySelectorAll('.hd-chip').forEach(function (c) { c.classList.remove('is-active'); });
      chip.classList.add('is-active');
      active[group.dataset.filter] = chip.dataset.value;
      applyFilters();
    });
  });

  /* Show "Read more" only when the text is actually cut off */
  document.querySelectorAll('.hd-card__more').forEach(function (btn) {
    var text = btn.previousElementSibling;
    if (text.scrollHeight > text.clientHeight + 2) btn.hidden = false;
    btn.addEventListener('click', function () {
      var open = text.classList.toggle('is-open');
      btn.textContent = open ? 'Show less' : 'Read more';
    });
  });
})();
</script>
