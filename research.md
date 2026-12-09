---
layout: default
title: Research
---

# Selected Research 

{% include figure.html src="/images/illustration_attention.png" paper="A tutorial on open-source large language models for behavioral science"
   alt="Diagram of a transformer layer: token embeddings pass through multiple attention heads (queries, keys, values and an attention matrix) to give contextualised embeddings, followed by feed-forward layers with residual connections." %}

<ul class="publications">
{% for pub in site.data.publications %}
  <li>
    {{ pub.authors | replace: "Hussain, Z.", "<strong>Hussain, Z.</strong>" }} ({{ pub.year }}).
    {% if pub.url %}<a href="{{ pub.url }}">{{ pub.title }}</a>{% else %}{{ pub.title }}{% endif %}{% unless pub.title contains '?' %}.{% endunless %}
    <em>{{ pub.venue }}</em>.
  </li>
{% endfor %}
</ul>

For a complete list, see my [Google Scholar]({{ site.scholar }}).
