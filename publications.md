---
layout: default
title: Publications
permalink: /publications/
author_profile: true
---

# Publications

{% if site.author.googlescholar %}
<p class="scholar-notice">You can also find my articles on my <a href="{{ site.author.googlescholar }}" target="_blank" rel="noopener">Google Scholar profile</a>.</p>
{% endif %}

{% assign conferences = site.data.publications.conferences %}
{% if conferences and conferences.size > 0 %}
## Conference Papers

<ul class="pub-list">
{% for pub in conferences %}
<li class="pub-entry">
  <div class="pub-authors">{{ pub.authors }}</div>
  <div class="pub-title">
    {% if pub.pdf and pub.pdf != "" %}<a href="{{ pub.pdf }}" target="_blank" rel="noopener">{{ pub.title }}</a>{% else %}{{ pub.title }}{% endif %}
  </div>
  <div class="pub-venue"><em>{{ pub.venue }}</em>, {{ pub.year }}{% if pub.note and pub.note != "" %} &mdash; {{ pub.note }}{% endif %}</div>
  <div class="pub-links">
    {% if pub.pdf    and pub.pdf    != "" %}<a href="{{ pub.pdf }}"    target="_blank" rel="noopener" class="btn">PDF</a>{% endif %}
    {% if pub.arxiv  and pub.arxiv  != "" %}<a href="{{ pub.arxiv }}"  target="_blank" rel="noopener" class="btn">arXiv</a>{% endif %}
    {% if pub.video  and pub.video  != "" %}<a href="{{ pub.video }}"  target="_blank" rel="noopener" class="btn">Video</a>{% endif %}
    {% if pub.code   and pub.code   != "" %}<a href="{{ pub.code }}"   target="_blank" rel="noopener" class="btn">Code</a>{% endif %}
    {% if pub.bibtex and pub.bibtex != "" %}<a href="{{ pub.bibtex | relative_url }}" class="btn">BibTeX</a>{% endif %}
  </div>
</li>
{% endfor %}
</ul>
{% endif %}

{% assign journals = site.data.publications.journals %}
{% if journals and journals.size > 0 %}
## Journal Articles

<ul class="pub-list">
{% for pub in journals %}
<li class="pub-entry">
  <div class="pub-authors">{{ pub.authors }}</div>
  <div class="pub-title">
    {% if pub.pdf and pub.pdf != "" %}<a href="{{ pub.pdf }}" target="_blank" rel="noopener">{{ pub.title }}</a>{% else %}{{ pub.title }}{% endif %}
  </div>
  <div class="pub-venue"><em>{{ pub.venue }}</em>, {{ pub.year }}</div>
  <div class="pub-links">
    {% if pub.pdf    and pub.pdf    != "" %}<a href="{{ pub.pdf }}"    target="_blank" rel="noopener" class="btn">PDF</a>{% endif %}
    {% if pub.doi    and pub.doi    != "" %}<a href="{{ pub.doi }}"    target="_blank" rel="noopener" class="btn">DOI</a>{% endif %}
    {% if pub.arxiv  and pub.arxiv  != "" %}<a href="{{ pub.arxiv }}"  target="_blank" rel="noopener" class="btn">arXiv</a>{% endif %}
    {% if pub.code   and pub.code   != "" %}<a href="{{ pub.code }}"   target="_blank" rel="noopener" class="btn">Code</a>{% endif %}
    {% if pub.bibtex and pub.bibtex != "" %}<a href="{{ pub.bibtex | relative_url }}" class="btn">BibTeX</a>{% endif %}
  </div>
</li>
{% endfor %}
</ul>
{% endif %}

{% assign preprints = site.data.publications.preprints %}
{% if preprints and preprints.size > 0 %}
## Preprints

<ul class="pub-list">
{% for pub in preprints %}
<li class="pub-entry">
  <div class="pub-authors">{{ pub.authors }}</div>
  <div class="pub-title">
    {% if pub.arxiv and pub.arxiv != "" %}<a href="{{ pub.arxiv }}" target="_blank" rel="noopener">{{ pub.title }}</a>{% else %}{{ pub.title }}{% endif %}
  </div>
  <div class="pub-venue"><em>{{ pub.venue }}</em>, {{ pub.year }}</div>
  <div class="pub-links">
    {% if pub.arxiv  and pub.arxiv  != "" %}<a href="{{ pub.arxiv }}"  target="_blank" rel="noopener" class="btn">arXiv</a>{% endif %}
    {% if pub.code   and pub.code   != "" %}<a href="{{ pub.code }}"   target="_blank" rel="noopener" class="btn">Code</a>{% endif %}
  </div>
</li>
{% endfor %}
</ul>
{% endif %}
