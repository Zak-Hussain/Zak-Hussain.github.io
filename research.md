---
layout: default
title: Research
---

# Research

My research compares how humans and large language models process information, and focuses on AI evaluations: measuring what AI systems can do and how they tend to behave.

{% include figure.html src="/images/human_like_web.png" paper="How human-like is LLM cognition?"
   alt="Diagram of an AI system: an input prompt passes through a neural network's internal state (weights, activations, circuits), shaped by its training data, architecture, objective function and learning rule, to produce behaviour such as a choice, a probability, or a verbal explanation." %}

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
