# Archived: Type/Region filters for the hyper-datafication page

Removed from the page on 2026-12-08. This folder starts with an underscore, so Jekyll does not publish it.

To bring the filters back:
1. Paste the **Markup** block into `_projects/hyper-datafication.md`, right after the line
   `{% assign stories = site.data.hyper_datafication | sort: "date" | reverse %}`.
2. Paste the **"no results" message** right after the closing `</div>` of `<div class="hd-list">`.
3. Paste the **Script** block at the very end of the page.
4. Paste the **Styles** block into `_sass/_project-cards.scss`.

The story list items still carry `data-type` and `data-region`, and every story in
`_data/hyper_datafication.yml` still has `type:` and `region:`, so nothing else needs to change.

## Markup

```liquid
{% assign types = stories | map: "type" | uniq | sort %}
{% assign regions = stories | map: "region" | uniq | sort %}

<div class="hd-filters" aria-label="Filter stories">
  <div class="hd-filter-group" data-filter="type">
    <span class="hd-filter-label">Type</span>
    <div class="hd-chips">
    <button type="button" class="hd-chip is-active" data-value="">All</button>
    {% for t in types %}<button type="button" class="hd-chip" data-value="{{ t | escape }}">{{ t }}</button>{% endfor %}
    </div>
  </div>
  <div class="hd-filter-group" data-filter="region">
    <span class="hd-filter-label">Region</span>
    <div class="hd-chips">
    <button type="button" class="hd-chip is-active" data-value="">All</button>
    {% if regions contains "Global" %}<button type="button" class="hd-chip" data-value="Global">Global</button>{% endif %}
    {% for r in regions %}{% if r != "Global" %}<button type="button" class="hd-chip" data-value="{{ r | escape }}">{{ r }}</button>{% endif %}{% endfor %}
    </div>
  </div>
</div>
```

## "No results" message

```html
<p class="hd-empty" hidden>No stories match these filters.</p>
```

## Script

Note: use `/* */` comments only, never `//`, because the live site squeezes the page onto one line.

```html
<script>
(function () {
  var items = document.querySelectorAll('.hd-item');
  var active = { type: '', region: '' };

  function applyFilters() {
    var shown = 0;
    items.forEach(function (item) {
      var ok = (!active.type || item.dataset.type === active.type) &&
               (!active.region || item.dataset.region === active.region);
      item.hidden = !ok;
      if (ok) shown++;
    });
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
})();
</script>
```

## Styles

```scss
.hd-filters {
  margin: 1.8em 0 1.2em;
}

.hd-filter-group {
  display: flex;
  align-items: baseline;
  gap: 0.6em;
  margin-bottom: 0.5em;
}

/* Buttons wrap within their own box, so a second line starts under the first button, not under the label */
.hd-chips {
  display: flex;
  flex-wrap: wrap;
  gap: 0.4em;
  flex: 1;
  min-width: 0;
}

.hd-filter-label {
  font-size: 0.78em;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.04em;
  color: #777;
  flex: 0 0 5.5em;
}

.hd-chip {
  font: inherit;
  font-size: 0.78em;
  padding: 0.25em 0.8em;
  border: 1px solid #cfe9dc;
  border-radius: 999px;
  background: #fff;
  color: #2d6a4f;
  cursor: pointer;
  transition: background 0.15s ease, color 0.15s ease;

  &:hover { background: #eaf7f1; }

  &.is-active {
    background: #1a9e6b;
    border-color: #1a9e6b;
    color: #fff;
  }
}

.hd-empty {
  font-size: 0.9em;
  color: #777;
}
```
