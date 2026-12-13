<h2 id="publications" style="margin: 30px 0px 10px;">Publications</h2>

<div class="publications">
<ol class="bibliography">
{% for link in site.data.publications.main %}
<li>
<div class="pub-row">
  <div class="col-sm-3 abbr" style="position: relative; padding: 0 15px;">
    <img src="{{ link.image }}" alt="{{ link.title | escape }}" class="teaser img-fluid z-depth-1" loading="lazy">
    {% if link.conference_short %}<abbr class="badge">{{ link.conference_short }}</abbr>{% endif %}
  </div>
  <div class="col-sm-9" style="position: relative; padding: 0 20px;">
    <div class="title"><a href="{{ link.pdf }}">{{ link.title }}</a></div>
    <div class="author">{{ link.authors }}</div>
    <div class="periodical"><em>{{ link.conference }}</em></div>
    <div class="links">
      {% if link.pdf %}<a href="{{ link.pdf }}" class="btn btn-sm z-depth-0" target="_blank" rel="noopener">PDF</a>{% endif %}
      {% if link.code %}<a href="{{ link.code }}" class="btn btn-sm z-depth-0" target="_blank" rel="noopener">Code</a>{% endif %}
      {% if link.page %}<a href="{{ link.page }}" class="btn btn-sm z-depth-0" target="_blank" rel="noopener">Project Page</a>{% endif %}
      {% if link.bibtex %}<a href="{{ link.bibtex }}" class="btn btn-sm z-depth-0" target="_blank" rel="noopener">BibTeX</a>{% endif %}
      {% if link.notes %}<p>{{ link.notes }}</p>{% endif %}
    </div>
  </div>
</div>
</li>
{% endfor %}
</ol>
</div>

