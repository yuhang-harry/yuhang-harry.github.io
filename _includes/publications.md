<div class="publication-heading" id="publications">
<h2>Publications</h2>
<div class="publication-filter" role="radiogroup" aria-label="Filter publications">
<input type="radio" name="publications" id="pub-selected" value="selected" checked>
<label for="pub-selected">Selected</label>
<input type="radio" name="publications" id="pub-all" value="all">
<label for="pub-all">All</label>
</div>
</div>
<div class="publications">
<ol class="bibliography" id="publication-list">
{% for paper in site.data.publications.main %}
<li class="pub-row{% if paper.selected %} is-selected{% endif %}{% if paper.pin_in_selected %} is-pinned{% endif %}">
<a class="paper-figure" href="{{ paper.blog | default: paper.page | default: paper.pdf }}" aria-label="{{ paper.title | escape }}{% if paper.blog %} — blog{% else %} — figure and project{% endif %}">
<img src="{{ paper.image }}" class="teaser" alt="{{ paper.acronym }} overview figure" loading="lazy">
</a>
<div class="paper-content">
<div class="paper-role">{{ paper.acronym }} · {{ paper.role }} · {{ paper.venue }}</div>
<div class="title">{% if paper.blog %}<a href="{{ paper.blog }}">{{ paper.title }}</a>{% elsif paper.pdf_label %}{{ paper.title }}{% else %}<a href="{{ paper.pdf }}">{{ paper.title }}</a>{% endif %}</div>
<div class="author">{{ paper.authors }}</div>
<p class="paper-summary">{{ paper.summary }}</p>
{% if paper.result %}<p class="paper-result">{{ paper.result }}</p>{% endif %}
{% if paper.contribution %}<p class="paper-contribution">Role: {{ paper.contribution }}</p>{% endif %}
<div class="links">
{% if paper.blog %}<a href="{{ paper.blog }}" class="btn">Read blog</a>{% endif %}
{% if paper.pdf %}<a href="{{ paper.pdf }}" class="btn">{{ paper.pdf_label | default: "Paper" }}</a>{% endif %}
{% if paper.code %}<a href="{{ paper.code }}" class="btn">Code</a>{% endif %}
{% if paper.page %}<a href="{{ paper.page }}" class="btn">Project &amp; demos</a>{% endif %}
</div>
</div>
</li>
{% endfor %}
</ol>
</div>
<script>
(() => {
  const list = document.getElementById('publication-list');
  const pinned = list.querySelector('.is-pinned');
  if (!pinned) return;
  const selected = document.getElementById('pub-selected');
  const originalPosition = document.createComment('Position in All');
  pinned.before(originalPosition);
  function updateOrder() {
    if (selected.checked) list.prepend(pinned);
    else originalPosition.after(pinned);
  }
  selected.closest('.publication-filter').addEventListener('change', updateOrder);
  window.addEventListener('pageshow', updateOrder);
  updateOrder();
})();
</script>
