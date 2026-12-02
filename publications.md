---
layout: default
title: Publications
---

# Publications

For a complete list, see my [Google Scholar profile]({{ site.scholar }}).

<ul class="publications">
{% for pub in site.data.publications %}
  <li>
    {{ pub.authors | replace: "Hussain, Z.", "<strong>Hussain, Z.</strong>" }} ({{ pub.year }}).
    {% if pub.url %}<a href="{{ pub.url }}">{{ pub.title }}</a>{% else %}{{ pub.title }}{% endif %}.
    <em>{{ pub.venue }}</em>.
  </li>
{% endfor %}
</ul>
