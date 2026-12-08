---
title: "Hyper-Datafication"
description: "A curated tracker of how AI development is reshaping data production."
tags: ["FAccT 2026", "Ongoing"]
order: 1
image: "/images/illustrations/third_person_factory.svg"
tracker: hyper_datafication
---

Part of my research looks at a trend my co-authors and I call **hyper-datafication** ([Wilson et al., FAccT 2026](https://arxiv.org/abs/2602.00056)). Frontier AI systems were first built on existing data such as web pages, books and code. But increasingly, frontier AI systems are being built on data actively created for this purpose. 

> **Hyper-datafication** is the industrialised production and accumulation of data for AI model development across three coupled processes:
> 1. the large-scale collection and recombination of existing data sources,
> 2. the use of AI systems to generate synthetic data, and
> 3. the creation of purpose-built data whose primary function is to serve as training input for AI systems rather than direct human use.


## Purpose-built data: the case of egocentric data

Within hyper-datafication, I am currently most interested in *egocentric data*, which is a clear example of purpose-built data (the third process in hyper-datafication). Egocentric data is video recorded from a person's own point of view while they carry out a task. The footage is of no use to the people who record it, but only exists to train robots to do the same work. Many of the stories below are about how this data is produced, and by whom.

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

## Examples of hyper-datafication

{% assign stories = site.data.hyper_datafication | sort: "date" | reverse %}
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
    {% if regions contains "Global" %}<button type="button" class="hd-chip" data-value="Global">Global</button>{% endif %}
    {% for r in regions %}{% if r != "Global" %}<button type="button" class="hd-chip" data-value="{{ r | escape }}">{{ r }}</button>{% endif %}{% endfor %}
  </div>
  <p class="hd-count"><span id="hd-count">{{ stories.size }}</span> stories</p>
</div>

<div class="hd-grid">
{% for story in stories %}
  <article class="hd-card hd-card--c{{ forloop.index0 | modulo: 3 }}" data-type="{{ story.type | escape }}" data-region="{{ story.region | escape }}">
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
  var grid = document.querySelector('.hd-grid');
  var cards = Array.prototype.slice.call(grid.querySelectorAll('.hd-card'));
  var active = { type: '', region: '' };
  var colCount = 0;

  /* Masonry: put each visible card in the currently shortest column, keeping newest-first order */
  function layout() {
    colCount = window.matchMedia('(max-width: 600px)').matches ? 1 : 2;
    grid.innerHTML = '';
    var cols = [];
    for (var i = 0; i < colCount; i++) {
      var col = document.createElement('div');
      col.className = 'hd-col';
      grid.appendChild(col);
      cols.push(col);
    }
    cards.forEach(function (card) {
      if (card.hidden) { cols[0].appendChild(card); return; }
      var target = cols.reduce(function (a, b) { return b.offsetHeight < a.offsetHeight ? b : a; });
      target.appendChild(card);
    });
  }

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
    layout();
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

  layout();
  window.addEventListener('resize', function () {
    var wanted = window.matchMedia('(max-width: 600px)').matches ? 1 : 2;
    if (wanted !== colCount) layout();
  });
})();
</script>
