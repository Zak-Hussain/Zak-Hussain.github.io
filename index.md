---
layout: default
title: Home
---

<img src="{{ '/images/WU_talk.jpeg' | relative_url }}" alt="Zak Hussain giving a talk to a seated audience">

I'm a computational cognitive scientist. [My PhD thesis](https://edoc.unibas.ch/entities/publication/c2ad611e-6dfe-48ee-aeba-aaca039e5a28) compared how humans and large language models (LLMs) process information. That research, and my work since, left me seriously concerned about [global catastrophic risks posed by frontier AI](https://www.youtube.com/watch?v=-Ef0ocEoBCs&list=PLEX6LQ9dGFuA).

My work now focuses on AI evaluations: measuring what AI systems can do and how they tend to behave. I'm a Technical AI Safety Research Fellow at [Illuminate Tech](https://illuminatetech.co.uk/), and an [independent scientific researcher](/research/).

I also regularly give talks, run workshops, and teach at summer and winter schools internationally on the opportunities, and increasingly the risks, of frontier AI. 

[See what I offer](/services/) or [get in touch](mailto:{{ site.email }}).

<p class="org-label">Worked/working with</p>

<ul class="org-logos">
{% for org in site.data.organisations %}
  <li><a href="{{ org.url }}"{% if org.logo_class %} class="{{ org.logo_class }}"{% endif %}>{% if org.logo %}<img src="{{ org.logo | relative_url }}" alt="{{ org.name }}" title="{{ org.name }}">{% else %}{{ org.name }}{% endif %}</a></li>
{% endfor %}
</ul>
