<h2 id="projects" style="margin: 30px 0px 10px;">Selected Projects</h2>

<div class="publications">
<ol class="bibliography">
{% for link in site.data.projects.main %}
<li>
<div class="pub-row">
  {% if link.image %}
  <div class="col-sm-3 abbr" style="position: relative; padding: 0 15px;">
    <img src="{{ link.image }}" alt="{{ link.title | escape }}" class="teaser img-fluid z-depth-1" loading="lazy">
    {% if link.project_short %}<abbr class="badge">{{ link.project_short }}</abbr>{% endif %}
  </div>
  {% endif %}
  <div class="col-sm-9" style="position: relative; padding: 0 20px;">
    <div class="title">
      {% if link.web %}<a href="{{ link.web }}">{{ link.title }}</a>{% else %}{{ link.title }}{% endif %}
    </div>
    {% if link.authors %}<div class="author">{{ link.authors }}</div>{% endif %}
    {% if link.abstract %}<p>{{ link.abstract }}</p>{% endif %}
    {% if link.project %}<div class="periodical"><em>{{ link.project }}</em></div>{% endif %}
    <div class="links">
      {% if link.pdf %}<a href="{{ link.pdf }}" class="btn btn-sm z-depth-0" target="_blank" rel="noopener">PDF</a>{% endif %}
      {% if link.code %}<a href="{{ link.code }}" class="btn btn-sm z-depth-0" target="_blank" rel="noopener">Code</a>{% endif %}
      {% if link.page %}<a href="{{ link.page }}" class="btn btn-sm z-depth-0" target="_blank" rel="noopener">Project Page</a>{% endif %}
      {% if link.web %}<a href="{{ link.web }}" class="btn btn-sm z-depth-0" target="_blank" rel="noopener">Website</a>{% endif %}
      {% if link.notes %}<p>{{ link.notes }}</p>{% endif %}
    </div>
  </div>
</div>
</li>
{% endfor %}
</ol>
</div>



